# Changelog

## 1.0.0 (not released yet)

The first release.

- Reads YAML 1.2.2 with the core schema from a text, bytes or a file into one plain value, to read by path or to walk, with the line
  and column of everything. Reads one document, or a stream of them.
- Limits on size, depth, values, texts and what aliases add, for files from strangers.
- An error is one sentence with its place. It never repeats a value. `ExplainPath` makes one for a value of the wrong type.
- `mergeKeys` in `Limits` reads the merge key `<<` of YAML 1.1.
- A `Builder` writes YAML that reads back the same. A reader of YAML 1.1 takes its texts, and the numbers of `AddInt`
  and `AddReal`, for the same. `Finish` names the call that was wrong, and `Limit`
  bounds what it writes.
- `Set` and `Remove` change a document. `Format`, `FormatIndented`, `FormatBytes` and `SaveFile` write one.
