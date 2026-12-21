# Trackers

- Trackers carry no per-call state: define them as caseless `enum`s with `static` methods rather than instantiable `struct`s, so call sites read `FooTracker.event()` instead of `FooTracker().event()`. The exception is a tracker that holds a value for the span of a single operation (e.g. `source`), which stays a `struct`.
