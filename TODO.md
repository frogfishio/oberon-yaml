# What remains

- `entries` has a lower default than in JSON, because values take more time and memory here. Make that cheaper.
- UTF-16 input, and a list or a map as a key: both `Unsupported` today.
- Edit a file and keep its comments and its layout.
- Report a lack of memory for text as `NoSpace`. The language stops the program there today.
- Compare with another program that reads YAML 1.2. libyaml reads 1.1. YAML::PP 0.026 for Perl reads 1.2.
- `Overflow` in the sentence of `ExplainPath` without the line of the number.
- `ExplainPath` with `WrongType` for a path that is only missing says "the document is a map, not a map". It could say that the status does not
  belong to the path.
