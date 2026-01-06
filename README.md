# leave-sigpipe-alone

Normally the Rust standard library code [sets](https://github.com/rust-lang/rust/blob/da476f1942868cdf94ed88b01ea31170cfe95047/library/std/src/sys/pal/unix/mod.rs#L173) `SIGPIPE` to `SIG_IGN` before `fn main()` runs, and [resets](https://github.com/rust-lang/rust/blob/da476f1942868cdf94ed88b01ea31170cfe95047/library/std/src/sys/process/unix/unix.rs#L368) it to `SIG_DFL` before executing subprocesses.

If you want the Rust standard library to never change `SIGPIPE` disposition you can use this crate:

```toml
[dependencies]
leave-sigpipe-alone = "0.1.0"
```

## Audit the Code

This crate is tiny and easily audited with the following command [^1]:

```sh
curl -H "User-Agent: $USER at $HOST" \
     -L https://crates.io/api/v1/crates/leave-sigpipe-alone/0.1.0/download |
tar --extract --gzip --to-stdout |
less
```

[^1]: but make sure you adhere to the [crates.io Data Access Policy](https://crates.io/data-access).

## Also See

You might also find these crates useful:
* [broken-pipe-kills](https://crates.io/crates/broken-pipe-kills) kills Rust programs in the face of `Broken pipe` errors by changing SIGPIPE disposition to `SIG_DFL` before `fn main()`.

## When Can I Use It?

Follow https://github.com/rust-lang/rust/issues/150588 for updates.
