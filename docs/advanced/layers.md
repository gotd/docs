---
sidebar_position: 9
---

# API layers and app version

Every Telegram client speaks one version of the API schema, its *layer*, and tells the
server which one when it connects. A client that presents itself as Telegram Desktop also
reports a Desktop version, and the two must agree. This page explains where the layer of
gotd comes from, what changing it means, and how to keep the reported version consistent,
also for sessions taken over from Telegram Desktop.

## What a layer is

The Telegram API is described by a TL schema. Each time Telegram adds or changes
constructors and methods, the schema gets a new number: the layer. The code of the `tg`
package is generated from such a schema, and its number is the constant `tg.Layer`:

```go
fmt.Println(tg.Layer) // 234 in v0.168.0
```

gotd takes the schema from the `dev` branch of
[Telegram Desktop](https://github.com/telegramdesktop/tdesktop)
(`Telegram/SourceFiles/mtproto/scheme/api.tl`, which ends with a line such as
`// LAYER 234`). The layer is therefore fixed when gotd is built: a given gotd release
speaks exactly one layer, and updating the layer means updating gotd.

## How the layer reaches the server

Until the first successful reply on a connection, gotd wraps every request in
`invokeWithLayer(initConnection(...))`, as Telegram Desktop does:

- `invokeWithLayer` carries the layer (`tg.Layer`, or `Options.Layer` if set);
- `initConnection` carries `api_id` and the device: `DeviceModel`, `SystemVersion`,
  `AppVersion`, `SystemLangCode`, `LangPack` and `LangCode` from `telegram.DeviceConfig`.

The server remembers both for the session and encodes its replies and updates for the
requested layer. Older layers stay supported for a long time, so a client on an older
gotd keeps working; it just doesn't see what newer layers added.

## Options.Layer is not a way to switch layers

`telegram.Options.Layer` changes only the number sent in `invokeWithLayer`. Requests are
still encoded, and replies decoded, with the constructors of `tg.Layer`:

- **A lower layer** makes the server send constructors of that older schema, which the
  `tg` package may not know or may decode differently. Expect `*bin.UnexpectedIDErr`
  ("unexpected id") and broken updates.
- **A higher layer** can't work at all: the code for its constructors doesn't exist.

To speak another layer, use a gotd release generated from it.

## The layer and the app version go together

Each Telegram Desktop release ships one `api.tl`, so for a real Desktop the pair of layer
and `app_version` is fixed. For example:

| Telegram Desktop | Layer |
| --- | --- |
| 7.4.0 – 7.4.4 | 233 |
| 7.4.6 – 7.4.7 | 234 |
| 7.5.0 | 236 |

A client that sends, say, `app_version` 7.4.7 with layer 233, or 6.9.1 with layer 234,
sends a pair no real Desktop sends, and stands apart from real clients. If you report a
Desktop version at all, report one released on the layer you speak.

### DeviceTDesktopWindows

`telegram.DeviceTDesktopWindows()` does this for you since v0.168.0. Its `AppVersion` is
the version of the tdesktop commit the schema was downloaded from: `make download_schema`
writes both into `telegram/tdesktop_version_gen.go` (`cmd/dltdver`), and a test fails if
the layer of the schema and of that version differ.

```go
client := telegram.NewClient(appID, appHash, telegram.Options{
	Resolver: telegram.TDesktopResolver(),
	Device:   telegram.DeviceTDesktopWindows(), // AppVersion "7.4.7 x64" on layer 234
})
```

### Your own DeviceConfig

If you build the device config yourself, derive the version from the layer instead of
writing it by hand, so that updating gotd changes both. `cmd/layermap gen` writes a table
of the Desktop releases of each layer, read from the tags of a tdesktop checkout:

```go
//go:generate go run github.com/gotd/td/cmd/layermap gen -tdesktop ../tdesktop -pkg device -o desktop_layers.go
```

```go
version, ok := device.DesktopVersion(tg.Layer) // newest stable Desktop of the layer
if !ok {
	// No stable Desktop on this layer yet: don't present the client as Desktop.
}
cfg := telegram.DeviceConfig{
	// ...
	AppVersion: version + " x64",
}
```

## Sessions from Telegram Desktop

A session imported from a Telegram Desktop `tdata` directory (`session/tdesktop`) was last
run by some Desktop version. Telegram Desktop updates itself in place and keeps its
authorization key, so a session that goes on with a **newer** version looks like a client
that was updated, which is what real users do all the time. A session that goes on with an
**older** version looks like nothing a real user does. Reports from users of
Desktop-compatible clients suggest that such a downgrade can get the account frozen:
treat it as a risk to avoid.

So the rule is: the version your client reports must not be older than the version that
last ran the session.

### Reading the version of a tdata

Every file of a `tdata` directory starts with `TDF$` and the version of Telegram Desktop
that wrote it (`7004007` is 7.4.7). Files are written at different times, so the newest
of them is the closest to the version that last ran the session.

```go
// Only the file headers: no passcode needed.
v, err := tdesktop.ReadAppVersion(os.DirFS(tdataDir))
fmt.Println(v) // 7.5.0

// Or with the accounts, from their own files.
accounts, err := tdesktop.Read(tdataDir, passcode)
fmt.Println(accounts[0].AppVersion)
```

### Refusing to downgrade at runtime

`tdesktop.CheckAppVersion` compares the version of a session with the `app_version` the
client reports and returns `*tdesktop.DowngradeError` if running it would downgrade it:

```go
device := telegram.DeviceTDesktopWindows()
if err := tdesktop.CheckAppVersion(account.AppVersion, device.AppVersion); err != nil {
	var downgrade *tdesktop.DowngradeError
	if errors.As(err, &downgrade) {
		// downgrade.Session is 7.5.0, downgrade.Client is 7.4.7:
		// keep the session aside until gotd is updated.
	}
	return err
}
```

### Checking before a release: layermap check

`cmd/layermap check` answers the question for a whole set of sessions while you develop:
may the gotd of this module run them, and if not, which release can?

```console
$ go install github.com/gotd/td/cmd/layermap@latest
$ layermap check -tdesktop ../tdesktop -mod . sessions/*/tdata
gotd v0.167.3: layer 234, reports Telegram Desktop 7.4.7 (newest stable Desktop of the layer)
sessions/a/tdata: Telegram Desktop 7.4.6 (layer 234): ok
sessions/b/tdata: Telegram Desktop 7.5.0 (layer 236): newer than gotd reports

Wait for a gotd release on a newer layer: none reports Telegram Desktop 7.5.0 or newer yet.
Until then don't run these sessions, it would downgrade them:
	sessions/b/tdata (7.5.0)
```

It reads the versions from the tdata headers, the layer and the reported version of the
module's gotd (the version `DeviceTDesktopWindows` sends, or for releases before v0.168.0
the newest stable Desktop of their layer), and the releases of gotd through the Go module
proxy. Exit codes:

| Code | Meaning |
| --- | --- |
| 0 | The module's gotd may run all the sessions. |
| 3 | A newer gotd release may: the output gives the `go get github.com/gotd/td@vX` of the oldest one. |
| 4 | No gotd release may yet: wait for one on a newer layer, and don't run the listed sessions until then. |
| 1 | Something failed, e.g. the tdesktop checkout doesn't know the version of a session yet (`git fetch --tags` there). |

Install the binary to use the exit codes in CI: `go run` turns any non-zero code into 1.

## Updating the layer

- Update gotd to the release with the new layer; don't override `Options.Layer` instead.
- When maintaining gotd itself, update the schema with `make download_schema generate`,
  which updates the schema and the version of `DeviceTDesktopWindows` together. Don't do it
  too early: the `dev` branch of tdesktop may move through several layers before a release.
- You don't need to update for every layer. Older layers keep working; update when you need
  what a new layer adds, or when the sessions you run come from a newer Telegram Desktop.
