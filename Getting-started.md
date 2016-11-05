Slog is quite simple to use, but very flexible. The following guides might help you get slog to do what you want fast. Feel free to reach out for more help on [slog gitter channel](https://gitter.im/slog-rs/slog).

* [I am writing a new application, and I want to use slog features.](#new-app)
* [I have an existing application, and would like an easy way to use slog features](#existing-app)
* [I want the users of my library to benefit from slog features](#lib).

## [New application](#new-app)

* Check [slog - logging to terminal example](https://github.com/slog-rs/misc/blob/fdf9b8e6b31c881785a98287d9a7bc543326ef0a/examples/compact-format.rs)
* Check [slog - logging to a file example](https://github.com/slog-rs/misc/blob/fdf9b8e6b31c881785a98287d9a7bc543326ef0a/examples/global_file_logger.rs)
* Check how [mussh (ssh multiplexer) setups up custom slog logging](https://github.com/rustyhorde/mussh/blob/a68f7743a2618ce961bfab8cf968f6a4acf9d17c/src/run/mod.rs#L116)
* Check how [shadowsocks-rust setups up custom slog logging](https://github.com/loggerhead/shadowsocks-rust/blob/master/src/my_logger.rs)

## [Existing application](#existing-app)

Generally existing applications should eventually use the same techniques as advised for [new apps](#new-app), but there are couple helpers to get up to speed without too much trouble.

* If you were using `env_logger` before, check [slog-envlogger README](https://github.com/slog-rs/envlogger)
* If you want to avoid converting your existing logging statements, check [slog scope example](https://github.com/slog-rs/misc/blob/fdf9b8e6b31c881785a98287d9a7bc543326ef0a/examples/scope-macros.rs)

## [Library](#lib)

* Check [slog example library](https://github.com/slog-rs/slog/tree/1925efe85ef3d7d64d3cd7fe9c6544195bd75ede/crates/example-lib), especially the main [`lib.rs`](https://github.com/slog-rs/slog/blob/1925efe85ef3d7d64d3cd7fe9c6544195bd75ede/crates/example-lib/lib.rs)