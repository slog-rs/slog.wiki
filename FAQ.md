##### Can I try slog without modifying my code (too much)?

Yes. See [slog-stdlog](http://dpc.pw/slog-rs/slog_stdlog/index.html) crate and [slog oldlogging examples](https://github.com/dpc/slog-rs/blob/master/examples/oldlogging.rs)

```
#[macro_use]
extern crate log;
extern crate slog_stdlog;

fn main() {
     slog_stdlog::init().unwrap();
     // Note: this `info!(...)` macro comes from `log` crate
     info!("standard logging redirected to slog");
 }
```