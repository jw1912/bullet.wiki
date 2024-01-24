## Provided Data Types

The specifications for the data formats are found in the [`bulletformat`](https://github.com/jw1912/bulletformat) crate.

Each provided binary data type implements `from_raw` which is recommended for use in datagen if your engine is written in Rust
(or you don't mind FFI).

All data types at present are 32 bytes, so you can use [`marlinflow-utils`](https://github.com/jnlt3/marlinflow) to shuffle
and interleave files.

Generally speaking, other than getting data in the required format via the methods described below, you won't need to think
about them at all unless you want to do custom inputs.

### AtaxxBoard

You can convert text format, where
- each line is of the form `<FEN> | <score> | <result>`
- `FEN` has 'x'/'r', 'o'/'b' and '-' for red, blue and gaps/blockers, respectively, in the same format as FEN for chess
- `score` is red relative and an integer
- `result` is red relative and of the form `1.0` for win, `0.5` for draw, `0.0` for loss

by using the command
```
cargo r -r --package bullet-utils --bin convertataxx <input file path> <output file path>
```

### ChessBoard

You can convert a [Marlinformat](https://github.com/jnlt3/marlinflow) file by running
```
cargo r -r --package bullet-utils --bin convertmf <input file path> <output file path> <threads>
```
it is up to the user to provide a valid Marlinformat file.

Additionally, you can convert legacy text format as in Marlinflow, where
- each line is of the form `<FEN> | <score> | <result>`
- `score` is white relative and in centipawns
- `result` is white relative and of the form `1.0` for win, `0.5` for draw, `0.0` for loss

by using the command
```
cargo r -r --package bullet-utils --bin convert <input file path> <output file path>
```

## Custom Data Types

Any type that implements the `BulletFormat` trait can be used in the trainer.
For example, `MarlinFormat` is implemented in the `bulletformat` crate, so it can be easily used if preferred. 