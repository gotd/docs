---
sidebar_position: 1
---

# Introduction

[**gotd**](https://github.com/gotd/td) is a Telegram MTProto API client in Go for
**users and bots**. It speaks the same low-level protocol as the official apps and
[TDLib](https://core.telegram.org/tdlib), giving you direct access to every method of
the [Telegram API](https://core.telegram.org/schema) — not just the Bot API.

```go
package main

import (
	"context"

	"github.com/gotd/td/telegram"
)

func main() {
	// Grab these from https://my.telegram.org/apps.
	client := telegram.NewClient(appID, appHash, telegram.Options{})
	if err := client.Run(context.Background(), func(ctx context.Context) error {
		// It is only valid to use client while this function has not returned
		// and ctx is not cancelled.
		api := client.API()

		// Now you can invoke MTProto RPC requests by calling the API.
		_ = api

		// Return to close client connection and free up resources.
		return nil
	}); err != nil {
		panic(err)
	}
	// Client is closed.
}
```

## Why gotd

* **Full MTProto 2.0** in pure Go: [every method](./basics/calling-the-api.md) of the
  Telegram API, with generated types for the whole schema and its documentation; no `any`.
* **You can see what it does.** Every connection, request, update and transfer is
  [measured](./advanced/observability.md) over OpenTelemetry. A Grafana dashboard and
  alerting rules ship with the library, and CI checks they cover every metric.
* **No silent update loss.** The [updates engine](./helpers/updates-recovery.md) recovers
  gaps through `getDifference`. When the server answers that a channel gap is too long,
  [`gaprecovery`](./helpers/updates-recovery.md#channel-gaps) reads the missing messages
  from the history, and whatever stays lost is a metric and an alert.
* **Sign-in that handles every server answer**: app, SMS and call codes, email codes and
  email setup, paid SMS, 2FA, sign-up and QR, as [states](./authentication/sign-in-states.md)
  like TDLib's. Verification checks are recognised and left to your application.
* **Fast transfers**: parallel downloads and uploads, through media-only datacenters
  when Telegram offers them. About 40–50 MiB/s each way was measured on one account.
* **Testable without Telegram**: script the server with `tgmock` and
  [test bots, sign-in and recovery](./advanced/testing.md) with no network.
  `tgtest` is an in-process MTProto server for tests of the client itself.
* **Robust**: reconnects with keepalive, datacenter migration, cancellation through
  context, and middleware for [rate limiting and FLOOD_WAIT](./helpers/middleware.md).
* **Light**: about 150 KB per idle client; thousands of clients in one process.
* **Secure**: follows Telegram's
  [security guidelines](https://core.telegram.org/mtproto/security_guidelines), with a
  secure PRNG, replay protection, 2FA and MTProxy support.

:::warning[Read this first]
Before using this library on a real account, read the
[**How To Not Get Banned**](./support.md#how-to-not-get-banned)
guide. Telegram may limit or ban accounts that behave abusively.
:::

## Installation

```bash
go get github.com/gotd/td@latest
```

gotd requires a reasonably recent Go version. The only mandatory inputs are your
application's `api_id` and `api_hash` — see
[Obtaining API credentials](./getting-started/obtaining-api-credentials.md).

## How the docs are organized

* **[Getting started](./getting-started/obtaining-api-credentials.md)** — credentials,
  your first client, and the boilerplate the examples use.
* **[Authentication](./authentication/user.md)** — signing in as a user or bot, QR
  login, 2FA, and persisting sessions.
* **[Basics](./basics/calling-the-api.md)** — calling the raw API, sending messages,
  handling updates, and a complete echo bot.
* **[Helpers](./helpers/message-sender.md)** — the high-level packages that make the
  API pleasant to use.
* **[Advanced](./advanced/transports-and-proxy.md)** — transports and proxies, running
  without `Run`, debugging, data export, and voice calls.
* **[Bot API](./botapi/overview.md)** — `gotd/botapi`, the Telegram Bot API surface
  implemented over MTProto instead of HTTP to `api.telegram.org`.

:::tip[Generated API reference]
Because of `pkg.go.dev` limitations, the generated `tg` package docs are hosted
separately at [**ref.gotd.dev**](https://ref.gotd.dev/pkg/github.com/gotd/td/tg.html).
This site covers the hand-written, higher-level parts of the library.
:::

## Looking for something higher level?

gotd is intentionally low level. If you want a more opinionated wrapper, the community
maintains [GoTGProto](https://github.com/celestix/gotgproto), which adds session
strings, peer storage and convenience helpers on top of gotd.
