# Testing without Telegram

Code built on gotd can be unit-tested with no network and no account: give it a `*tg.Client`
over [`tgmock.Invoker`](https://ref.gotd.dev/pkg/github.com/gotd/td/tgmock.html), a function
that receives every request and returns the server's answer. The test both scripts the server
and checks what was sent:

```go
var sent []*tg.MessagesSendMessageRequest
api := tg.NewClient(tgmock.Invoker(func(req bin.Encoder) (bin.Encoder, error) {
	if r, ok := req.(*tg.MessagesSendMessageRequest); ok {
		sent = append(sent, r)
	}
	return &tg.Updates{}, nil
}))
bot := echo(api) // your tg.UpdateDispatcher

user := &tg.User{ID: 10, AccessHash: 42}
msg := &tg.Message{ID: 7, PeerID: &tg.PeerUser{UserID: 10}, Message: "hello"}
err := bot.Handle(ctx, &tg.Updates{
	Updates: []tg.UpdateClass{&tg.UpdateNewMessage{Message: msg}},
	Users:   []tg.UserClass{user},
})
// sent[0].Message == "hello", sent[0].Peer is the user
```

Errors are scripted the same way: `tgerr.New(420, "FLOOD_WAIT_3")`,
`tgerr.New(401, "SESSION_PASSWORD_NEEDED")`.

The [recipes](https://github.com/gotd/td/tree/main/examples/testing) run in gotd's CI:

| Recipe | What it shows |
| --- | --- |
| [bot_test.go](https://github.com/gotd/td/blob/main/examples/testing/bot_test.go) | A bot's handler fed an update, the reply checked |
| [signin_test.go](https://github.com/gotd/td/blob/main/examples/testing/signin_test.go) | [`auth.Session`](../authentication/sign-in-states) with an email code, a typo and 2FA |
| [gap_test.go](https://github.com/gotd/td/blob/main/examples/testing/gap_test.go) | A channel gap recovered by [`gaprecovery`](../helpers/updates-recovery#channel-gaps) |
| [download_test.go](https://github.com/gotd/td/blob/main/examples/testing/download_test.go) | A download with a `FLOOD_WAIT` in the middle |

For tests of the whole client (connection, encryption, sessions) gotd has an in-process
MTProto server, [`tgtest`](https://ref.gotd.dev/pkg/github.com/gotd/td/tgtest.html), which
its own tests use.

## Record and replay a session

[`telegram/replay`](https://ref.gotd.dev/pkg/github.com/gotd/td/telegram/replay.html) records
what a client sent and got, and plays it back in a test with no network:

```go
// Once, against Telegram or teled, with a test account.
rec := replay.NewRecorder(file, replay.RecorderOptions{})
rec.Apply(&opts) // the middleware and the update handler of opts

// In the test.
p, err := replay.Load(file, replay.PlayerOptions{})
api := tg.NewClient(p) // the recorded answers and errors
err = p.Run(ctx, handler, func(ctx context.Context) error {
	return bot.Start(ctx, api)
})
require.NoError(t, p.Left()) // every recorded call was made
```

A call gets the answer of the next recorded call of its method (`Strict` matches the request
byte for byte too). Updates come to the handler in the same places of the session: each after
the calls recorded before it. A record holds the texts, phones and media of the session: keep
records of test accounts only.

