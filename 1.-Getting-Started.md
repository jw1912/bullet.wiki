You can use `bullet` as a crate:
```toml
bullet = { git = "https://github.com/jw1912/bullet", features = ["cuda"] }
```
or by editing and running one of the examples:
```
cargo r -r --example <example name> --features cuda
```
Note that whilst CPU training is supported, not all features are available and it is really not optimised for it,
so if you need to train on CPU you can use the [legacy branch](https://github.com/jw1912/bullet/tree/legacy).

A basic inference example is included in [examples/simple](/examples/simple.rs), and if you've never
trained an NNUE before it is recommended to start with an architecture and training schedule similar to it.
