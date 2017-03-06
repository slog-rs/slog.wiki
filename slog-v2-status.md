Existing crates of `slog` ecosystem are being ported.

## Using slog v2 and versioning

Slog v2 will is being developed in the 0.x.y model, that was used to release `1.0.0`. `slog 2.0.0-1.0` should be treated as `0.1.0` version was, just working toward `2.0.0` release.

It's recommended to use the following to specify the dependeny on pre-release versions of crates ported to slog.

```
slog = ">= 2.0.0-x, < 2.0.0-(x+1)"
```

eg.

```
slog = ">= 2.0.0-1, < 2.0.0-2"
````

# Latest set of ported core crates

```
slog = "2.0.0-1.0"
slog-async = "2.0.0-1.0"
slog-json = "2.0.0-1.0"
slog-bunyan = "2.0.0-1.0"
slog-term = "2.0.0-1.0"
slog-scope = "2.0.0-1.0"
slog-stdlog = "2.0.0-0.1"
slog-envlogger = "2.0.0-1.0"
```