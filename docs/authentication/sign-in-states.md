---
sidebar_position: 2
---

# Sign-in states

After `auth.sendCode` Telegram can answer in many ways: a code in the app, by SMS, a call, a
code sent to an email, a request to set up an email first, a code only after a payment, or a
sign-in without any code. [`auth.Session`](https://ref.gotd.dev/pkg/github.com/gotd/td/telegram/auth.html#Session)
walks all of them as states, like TDLib's `authorizationState`:

| State | When | Input |
| --- | --- | --- |
| `WaitCode` | a code was sent (app, SMS, call, flash or missed call, Fragment, Firebase SMS, word/phrase) | `Code`, `Resend`, `ReportMissing` |
| `WaitEmailAddress` | the server asks to set up a login email first | `SetEmail` |
| `WaitEmailCode` | a code was sent to the email (while setting it up, or as the sign-in method) | `EmailCode`, `Email` (Google or Apple token), `ResetEmail` |
| `WaitPayment` | the code is sent only after a payment | pay in the store, then `HandleSentCode` with `updateSentPhoneCode` |
| `WaitPassword` | 2FA, after any step | `Password` |
| `WaitRegistration` | the number is not registered | `SignUp` after the user accepts the terms |
| `Ready` | signed in | |

```go
s := auth.NewSession(client.Auth(), phone, auth.SessionOptions{})
st, err := s.Start(ctx)
for err == nil {
	switch st := st.(type) {
	case auth.WaitCode:
		st, err = s.Code(ctx, ask("Code"))
	case auth.WaitEmailAddress:
		st, err = s.SetEmail(ctx, ask("Email for login"))
	case auth.WaitEmailCode:
		st, err = s.EmailCode(ctx, ask("Code sent to "+st.Pattern))
	case auth.WaitPassword:
		st, err = s.Password(ctx, auth.PasswordHashFor([]byte(ask("Password, hint: "+st.Hint))))
	case auth.WaitRegistration:
		st, err = s.SignUp(ctx, ask("First name"), "")
	case auth.Ready:
		return nil
	}
}
return err
```

- On an RPC error the state stays, so a mistyped code can be entered again: tell
  `PHONE_CODE_INVALID`, `EMAIL_CODE_INVALID` and others apart with `tgerr.Is`.
- `Resend` sends the code by `NextType` only after `ResendAfter`; it returns `ErrCannotResend`
  otherwise, without a request.
- The state is a plain value: a web UI can keep the `Session` between requests.
- [`auth.Flow`](./user.md) runs on `Session` too: implement the optional
  `auth.EmailAuthenticator` to answer the email steps.

## Verification checks

Telegram may answer a sign-in request with a check that the client is a genuine app: Play
Integrity (`INTEGRITY_CHECK_CLASSIC_…`), an APNs secret (`APNS_VERIFY_CHECK_…`) or a reCAPTCHA
(`RECAPTCHA_CHECK_…`), or send the code by Firebase SMS only after a token. gotd recognises
these and leaves the token to your application, as TDLib does; it ships no credentials and
obtains no tokens:

```go
h := verify.Handlers{
	ReCaptcha: func(ctx context.Context, r *verify.Required) (string, error) {
		return showCaptcha(ctx, r.KeyID, r.Action) // your UI
	},
}
client := telegram.NewClient(appID, appHash, telegram.Options{
	Middlewares: []telegram.Middleware{h.Middleware()},
})
```

Without a handler for a check, the request fails with
[`*verify.Required`](https://ref.gotd.dev/pkg/github.com/gotd/td/telegram/verify.html#Required);
`verify.Wrap` sends it again later with the token. For Firebase SMS, set
`SessionOptions.Firebase` (or implement `auth.FirebaseSMSProvider` for `auth.Flow`) and
`CodeSettings.AllowFirebase`.

How these tokens are obtained is up to you and to the terms of Telegram, Google and Apple.
