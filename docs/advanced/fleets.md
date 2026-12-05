# Fleets

For hundreds or thousands of accounts in a process, metrics labelled by account don't work:
accounts × methods × DCs × histogram buckets is millions of series, and a line per account
tells nothing. [`telegram/fleet`](https://ref.gotd.dev/pkg/github.com/gotd/td/telegram/fleet.html)
watches the accounts as one fleet:

- how many accounts are in each state, and how they move between states;
- which accounts stand out from the others;
- an event when an account is lost, with what it did before.

```go
f, err := fleet.New(fleet.Options{
	MeterProvider: meterProvider,
	OnEvent: func(e fleet.Event) {
		if e.Dump != nil { // auth_lost, frozen or banned
			log.Warn("account lost", "account", e.Account, "reason", e.Reason,
				"summary", e.Dump.Summary())
		}
	},
})
for _, name := range accounts {
	opts := telegram.Options{MeterProvider: meterProvider /* , Middlewares: … */}
	acc := f.Account(name)
	acc.Apply(&opts) // after the other middlewares of opts
	clients[name] = telegram.NewClient(appID, appHash, opts)
}
```

Give all clients one `MeterProvider` without an account attribute: their `gotd.client.*`
metrics then sum over the fleet, and the fleet's own metrics tell the accounts apart.

## States

The state of an account is the worst of what is known about it:

| State | When |
| --- | --- |
| `idle` | not connected yet, or `Account.Stopped` |
| `ready` | connected, nothing wrong |
| `flood_wait` | waiting out a `FLOOD_WAIT` |
| `connecting`, `disconnected` | the primary connection |
| `frozen` | requests fail with `FROZEN_METHOD_INVALID`, or `OnFrozen` |
| `auth_lost` | the session was revoked or terminated (`OnAuthLost`, `telegram.IsAuthLost`) |
| `banned` | `PHONE_NUMBER_BANNED`, or the account is deleted |

A successful request that needs an authorization brings an account back from `auth_lost`.
The end of a freeze is not visible in requests (a frozen account can still read): an account
leaves `frozen` after `Options.FrozenTTL` (2 hours) or `Account.SetFrozen(false, "")`.

Each change is an `Event` with the reason (the RPC error type). Before `frozen`, `auth_lost`
and `banned` it carries the [black box](observability#black-box) record of the account, 64
entries by default (about 8 KB an account).

## Outliers

The fleet sums four signals per account over a window (10 minutes): requests, errors, seconds
of flood wait and disconnects. An account is an outlier by a signal when it has more than 5
times the median of the fleet, and more than a floor (10 errors, 60 s of flood wait,
5 disconnects). `Fleet.Outliers`, `Fleet.Worst(signal, n)` and `Fleet.Statuses` read them at
any time.

## Metrics, dashboard and alerts

| Metric | |
| --- | --- |
| `gotd.fleet.accounts{state}` | accounts by state |
| `gotd.fleet.transitions{from,to}` | state changes |
| `gotd.fleet.outliers{signal}` | accounts that stand out |
| `gotd.fleet.signal.median{signal}` | what a usual account does |
| `gotd.fleet.worst{signal,account}` | the 5 worst accounts per signal, by name |

Only `worst` names accounts, and it is bounded. Collecting the metrics of 10 000 accounts
takes about 12 ms; the middleware costs about 300 ns a request.

gotd's [dashboard](observability#dashboard-and-alerts) has a "Fleet" row, and its alerts include
three on shares of the fleet, so they fit ten accounts and ten thousand: more than 1% of the
accounts lost in an hour, more than 20% without a connection for 10 minutes, outliers for
30 minutes.

## Running a fleet

`fleet.Manager` runs the clients too. It keeps the accounts and their sessions in a `Store`
(`DirStore`: a directory per account, owner-only files; `MemoryStore` for tests), starts
them, restarts a client after an error with a backoff, and stops an account for good when its
authorization is lost or it is banned:

```go
m, err := fleet.NewManager(fleet.ManagerOptions{
	Store:   fleet.DirStore{Dir: "accounts"},
	Fleet:   f, // the fleet above, or a default one
	AppID:   appID,
	AppHash: appHash,
	Options: func(s fleet.Spec) (telegram.Options, error) {
		return telegram.Options{Resolver: proxies[s.Group]}, nil
	},
	Run: func(ctx context.Context, m *fleet.Member) error {
		return work(ctx, m.Telegram().API()) // nil stops the account, an error restarts it
	},
	OnStop: func(s fleet.Spec, err error) { /* fleet.IsFinal(err): sign in again */ },
})
go m.Run(ctx)
```

At runtime: `Add`, `Remove` (with its session), `Start`, `Stop`, `Restart`, and
`Pause(name, reason)` / `Resume`, kept in the store across restarts of the process.

`Spec.Group` is what accounts share and can fail together, e.g. their proxy. `Fleet.Groups`
and `gotd.fleet.group.connected` tell a dead proxy (a whole group disconnected) from banned
accounts; the `GotdFleetGroupDown` alert fires for it.

### Health checks

The Manager checks every running account every 15 minutes, spread at random, and on demand
with `Check(name)`. The default check asks the server who the account is, which proves the
connection and the authorization; for a frozen account it also reads the freeze state, the
only way to learn that a freeze is over. The last check is in `Status.Health`.

`Manager.Healthz(0.5)` is an `http.Handler` for a load balancer or a probe: the report as JSON,
with status 503 when more than half of the running accounts are not ready.

### Hooks

| `fleet.Options` | Called when |
| --- | --- |
| `OnEvent` | an account changes state |
| `OnLost` | an account gets frozen, loses its authorization or is banned, with its black box record |
| `OnFloodWait` | a request of an account gets a `FLOOD_WAIT` |
| `OnTimeout` | a request of an account gets no answer in time |
| `OnOutlier` | an account becomes an outlier by a signal, once until it is not |

Hooks run on the goroutine of their cause and must not block. With a Manager they can act, e.g.
pause an account that stands out by flood waits:

```go
OnOutlier: func(o fleet.Outlier) {
	if o.Signal == fleet.FloodWait {
		go m.Pause(ctx, o.Status.Account, "flood wait outlier")
	}
},
```

### Importing accounts

`Manager.Import(ctx, spec, data)` adds an account with a session from elsewhere; it signs in
with no code:

| From | Decode with |
| --- | --- |
| Telegram Desktop `tdata` | `tdesktop.Read(path, passcode)`, then `session.TDesktopSession(account)` |
| Telethon `StringSession` | `session.TelethonSession` |
| Pyrogram session string (all three formats) | `session.PyrogramSession` |
| GramJS `StringSession` | `session.GramJSSession` |
| gogram session string | `session.GogramSession` |
| any of the strings | `session.StringSession` tells the format by its shape |

### HTTP API

`fleethttp.Handler(m, opts)` serves the Manager over HTTP, for an admin page or a script:

```go
mux.Handle("/admin/", http.StripPrefix("/admin", fleethttp.Handler(m, fleethttp.Options{})))
```

| Route | Does |
| --- | --- |
| `GET /accounts`, `GET /accounts/{name}` | spec, running, state, DC, signals, last health check |
| `POST /accounts` | add an account; with `"session"`, import one (only with `Options.Import`) |
| `PUT /accounts/{name}` | change the group and labels; a running account restarts with them |
| `DELETE /accounts/{name}` | stop the account, delete it with its session |
| `POST /accounts/{name}/start`, `stop`, `restart`, `pause`, `resume`, `check` | as the Manager's methods; `pause` takes `{"reason": "..."}` |
| `GET /accounts/{name}/blackbox` | the black box record, JSON lines |
| `GET /fleet` | accounts by state, groups, outliers and worst accounts by signal |
| `GET /healthz` | `Manager.Report`, 503 when not OK |

The handler has no authentication of its own: serve it on a private address or wrap it in
yours. It can stop every account, and with `Options.Import` it takes sessions, which are
credentials; it never returns one. `Options.ReadOnly` serves only the reads.

### Lazy accounts and budgets

With thousands of accounts, most are needed now and then, and everything a fleet does at once
(starting, reconnecting after a proxy comes back) hits the same proxies and addresses at once.

An account with `Spec.Lazy` is not started with the others. `Manager.Do` starts it when it is
needed, waits until its client is up and calls the function with it; the Manager stops it after
`ManagerOptions.IdleTimeout` (5 minutes) without a call. An idle account has no connection and
no goroutines. `Do` works the same for an account that runs anyway, and returns
`fleet.ErrNotRunning` for one that is stopped or paused.

```go
err := m.Do(ctx, "support-7", func(ctx context.Context, member *fleet.Member) error {
	_, err := member.Telegram().API().MessagesSendMessage(ctx, req)
	return err
})
```

Budgets are connections and requests per second, shared by the clients of a group
(`ManagerOptions.Limits`, called once per group) and by all clients (`ManagerOptions.Total`):

```go
fleet.ManagerOptions{
	// A thousand accounts start over a minute, not in one second; so do their
	// reconnects when a proxy comes back.
	Total: fleet.Limit{Connects: 20, ConnectBurst: 20},
	Limits: func(group string) fleet.Limit {
		return fleet.Limit{Connects: 5, Requests: 30, RequestBurst: 10}
	},
}
```

A client waits for a connection in its resolver and for a request in a middleware put before the
others, so the fleet's request signals don't count the wait. `gotd.fleet.limit.wait` records
the waits by group and kind (`connect`, `request`); a rise means the budget is what holds the
fleet back. Zero rates are no limit, the default.

A budget keeps a fleet within what its addresses are allowed; it is not a way around
Telegram's limits for an account, which still answers with `FLOOD_WAIT`.

### Headroom

`fleet.Options.Headroom` takes a `headroom.Model` shared by the accounts: each counts its
requests against it, and the first flood wait of one account teaches the ceiling to all.
`Account.Headroom()` gives an account's headroom by class of requests, `Fleet.Headroom()` the
least and the median over the accounts with the worst by name, `gotd.fleet.headroom` the same
without an account label; `fleethttp` serves both. See
[Observability](observability#headroom-to-the-limits).

## Testing a fleet

[teled](https://github.com/gotd/teled), a Telegram server in Go, runs in a test with
`teledtest` and can fail the way Telegram and networks do, so a fleet's handling of a bad day
is tested before it happens:

```go
srv := teledtest.NewMemory(t)               // in memory, no container
accounts, err := srv.SignUpMany(ctx, 1000, 16) // sessions of signed-up accounts
proxy := srv.Proxy()                         // what a group connects through

m, err := fleet.NewManager(fleet.ManagerOptions{
	Store: fleet.NewMemoryStore(),
	Options: func(s fleet.Spec) (telegram.Options, error) {
		return proxy.ClientOptions(nil), nil
	},
	// ...
})
// m.Import each account's session, go m.Run(ctx), then:

f := srv.Faults()
f.Freeze(user.ID, time.Now().Add(30*24*time.Hour)) // app config and FROZEN_METHOD_INVALID
f.Ban(user.ID)                                     // USER_DEACTIVATED_BAN
f.Revoke(user.ID)                                  // AUTH_KEY_UNREGISTERED
f.FloodWait(user.ID, "messages.*", 30*time.Second)
f.Add(user.ID, faults.Rule{Method: "help.getConfig", Drop: true}) // no answer
proxy.Down()                                       // the whole group disconnects
```

teled's `e2e/fleet_test.go` does all of it with `fleet.Manager` and checks that the fleet
tells the accounts apart; it runs 1000 accounts in about 20 seconds.

## What an account costs

An idle connected client is 7 goroutines and about 80 KB (12 goroutines and 100 KB before
v0.176.0), measured with `GOTD_COST_CLIENTS=1000 go test -run TestClientCost -v ./telegram/`
against the in-process test server (the figure includes the server). A lazy account costs
nothing while it is idle.
