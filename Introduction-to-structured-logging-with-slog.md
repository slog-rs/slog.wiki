## Overview

`slog` separates concepts of creating log records from actually handling log records. For Log record creation `slog` provides `Logger`s that can form hierarchies. For log record handling the concept of `Drain`s is introduced.

## Drains

Since usually only the end application itself, knows the details on which logs, when, and where should be stored, root `Drain` is usually created somewhere early in the `main` function.

`slog`'s Drains are simply `structs` implementing a [`Drain` trait](http://dpc.pw/slog-rs/slog/trait.Drain.html).

Let's take a look at the simplest `Drain`: a [`slog::Discard`](http://dpc.pw/slog-rs/slog/struct.Discard.html) . It's a drain that simply drops any logging records that are send to it. Because of that, it can never return any error: `type Error = Never`.

A more interesting `Drain` is a [`slog::LevelFilter`](http://dpc.pw/slog-rs/slog/struct.LevelFilter.html). It's a generic struct that wraps another drain (`D : Drain`), and forwards to it only logging `Record`s that have logging level equal or higher then a given value. Because the underlying drain can potentially return an error, `LevelFilter` will return such error (`type Error = D::Error`).

`LevelFilter` shows another benefit of `slog` `Drain`s - they are composable. Due to Rust generic system, multiple drains can be combined together, and compiled to very efficient code, with endless possibilities for writing new `Drain`s providing new features.

A root `Drain` is a drain that never returns any Errors (`type Error = Never`). It's an important distinction since `Logger`s can only be build on top of `Drain`s that can't return an error. Depending on the application requirements, a [`slog::Fuse`](http://dpc.pw/slog-rs/slog/struct.Fuse.html) or [`slog::IgnoreErr`](http://dpc.pw/slog-rs/slog/struct.IgnoreErr.html) can typically be used to either panic on errors, or ignore them completely. More sophisticated custom strategies like fallback, etc. can easily be implemented, with most useful ones possibly added to standard `slog` or one of associated crates.

Libraries typically should not build their own drains, and instead rely on `Logger`s provided by the library user. A typical `log` crate-backward-compatibile approach has been documented in [`slog`-using example library](https://github.com/dpc/slog-rs/blob/master/crates/example-lib/lib.rs).

## Loggers

TBD

## Crates

TBD