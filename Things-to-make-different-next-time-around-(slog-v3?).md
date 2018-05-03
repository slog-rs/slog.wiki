* The whole defaulting to disable debug and trace in release build is probably a bad idea.
* `Drain::log` to take `&SendSyncRefUnwindSafeKV` or something, instead of `Owned`.
* Make `Logger` a trait so people can extend it.