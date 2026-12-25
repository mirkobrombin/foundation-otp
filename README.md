# otp

One-time codes for Foundation programs, the six digits that an authenticator application shows. It
follows RFC 4226 for counters and RFC 6238 for the clock.

- `New` makes a random `Secret`, `Parse` reads one in base32 and `Of` takes its bytes. `Text` writes
  it back in base32.
- `URI` returns the address to show as a QR code, which applications read.
- `Verify` checks a code against a time and allows for clocks that differ. It returns the counter of
  the code. Keep it and pass it next time, so that no code works twice.
- `At` and `AtTime` return the code for a counter or a time.

A secret has six digits, thirty seconds and SHA-1, which nearly every application expects. Its
fields `Digits`, `Period` and `Algorithm` change that. Six digits are quickly guessed, so limit how
often a user may try.

## Use

```
dependency otp ^0.1.0 registry foundation
```

```foundation
import otp

fn accepts(stored String, code String, now u64, last u64) Option<u64> {
    const secret = otp.Parse(stored) else {
        return .None
    }
    secret.Verify(code, now, 1, last)
}
```

The tests check every code that the two documents list.

## License

MIT OR Apache-2.0.
