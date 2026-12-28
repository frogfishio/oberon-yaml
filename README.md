# @oberon/yaml

Reads YAML 1.2.2 with its core schema, changes it, and writes it. A whole file becomes one plain value: read it by path, or walk
through it. Every value knows its line and column. There is nothing to close and no storage to provide.

```oberon
(* Read a configuration: single settings, a list, and every value with its
   place. Then write one. *)
MODULE Main;
IMPORT YAML, Console := IO.Console, Text;

CONST Service = """
  # The demo service
  title: demo
  server:
    host: localhost
    port: 9000
    country: no          # a text, as in all of YAML 1.2
  routes:
  - path: /
    methods: [GET, HEAD]
  - path: /admin
    hosts: {a.example: 3}
  notes: |
    Two lines
    of text.
  """;

PROCEDURE Say(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = 0) END Say;

(* Everything below a map or an array. *)
PROCEDURE Walk(value: YAML.Value);
VAR item: YAML.Value; i: INTEGER;
BEGIN
  i := 0;
  WHILE YAML.Next(value, i, item) DO
    Say("line " + Text.FromInt(YAML.Line(item)) + ": " + YAML.Path(item) + " is " + YAML.KindName(YAML.Kind(item)));
    Walk(item)
  END
END Walk;

PROCEDURE Written(): STRING;
VAR b: YAML.Builder; text: STRING; err: YAML.Error;
BEGIN
  YAML.BeginMap(b);
    YAML.PutText(b, "country", "no");
    YAML.PutInt(b, "port", 9000);
    YAML.AddKey(b, "routes"); YAML.BeginArray(b);
      YAML.AddText(b, "/"); YAML.AddText(b, "/admin");
    YAML.EndArray(b);
  YAML.EndMap(b);
  ASSERT(YAML.Finish(b, text, err) = YAML.Ok)
RETURN text
END Written;

PROCEDURE main(): INTEGER;
VAR doc, routes, route: YAML.Value; err: YAML.Error; port, retries, weight, i: INTEGER; path, country: STRING;
BEGIN
  IF YAML.Parse(Service, doc, err) # YAML.Ok THEN Say(YAML.Explain(err)) END;

  ASSERT(YAML.GetInt(doc, "server.port", port) = YAML.Ok);
  ASSERT(port = 9000);
  ASSERT((YAML.GetText(doc, "server.country", country) = YAML.Ok) & (country = "no"));
  retries := 5;                                    (* the default *)
  ASSERT(YAML.GetInt(doc, "server.retries", retries) = YAML.Missing);
  ASSERT(retries = 5);
  ASSERT(YAML.GetInt(doc, "server.host", port) = YAML.WrongType);

  (* A key with a dot goes in quotes. *)
  ASSERT(YAML.GetInt(doc, "routes[1].hosts.'a.example'", weight) = YAML.Ok);
  ASSERT(weight = 3);

  ASSERT(YAML.Get(doc, "routes", routes) = YAML.Ok);
  i := 0;
  WHILE YAML.Next(routes, i, route) DO
    ASSERT(YAML.GetText(route, "path", path) = YAML.Ok);
    Say("route " + path)
  END;
  Walk(doc);

  (* A mistake is one sentence, and doc stays as it was. *)
  ASSERT(YAML.Parse("server:\n  port:9000\n  host: localhost\n", doc, err) = YAML.Syntax);
  ASSERT(YAML.Explain(err) = "line 2, column 7: a space is missing after this colon");
  ASSERT(YAML.GetInt(doc, "server.port", port) = YAML.Ok);

  (* These texts and this number read back the same, also in YAML 1.1. *)
  ASSERT(Written() = "country: \"no\"\nport: 9000\nroutes:\n  - /\n  - /admin\n")
RETURN 0
END main;
END Main.
```

Do you choose the format of a new settings file? Take TOML with `@oberon/toml`: it has one way to write a thing, and no indentation
that can go wrong.

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept
it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/yaml 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## Read a file

`LoadFile` reads a file, `Parse` a text and `ParseBytes` the bytes of one. Each gives `Ok` or the status of the first mistake.
`doc` changes only on `Ok`, so a program that reads its settings again keeps the old ones after a mistake. An empty file is a null.

These want one document, and give `ManyDocuments` at the start of a second one. `LoadAll`, `ParseAll` and `ParseAllBytes` read a
stream of any number. Their result is an array: walk it with `Next`, or read `[1].server.port`.

A text in quotes and a block text are always a `String`. A plain text has the type that the core schema of YAML 1.2 gives it:

| Kind | Plain texts |
| --- | --- |
| `Null` | `null` `Null` `NULL` `~` and nothing at all |
| `Boolean` | `true` `True` `TRUE` `false` `False` `FALSE` |
| `Integer` | `12` `-7` `+7` `0o17` `0x1F`, and `012`, which is 12 |
| `Float` | `1.5` `.5` `1.` `1e3` `.inf` `-.inf` `.nan` and the other two ways to write those |
| `String` | everything else: `no` `on` `yes` `2026-12-26` `12:30` `1_000` `1.2.3` |

The other two kinds are `Map` and `Array`. The tags `!!str !!int !!float !!bool !!null !!map !!seq` and `!` alone work as the
specification says: `!!int "7"` is an integer. A tag that does not fit its value is an error.

`mode: 0644`, as Ansible files have it, is therefore 644 here, and 420 in a reader of YAML 1.1. If it is a file mode, take the text
from `GetSource`.

## Get a value

`GetInt`, `GetReal`, `GetBool` and `GetText` take a path and give a status. Only `Ok` changes the result, so put a default in it
first:

```oberon
port := 8080;
status := YAML.GetInt(doc, "server.port", port);
IF (status # YAML.Ok) & (status # YAML.Missing) THEN Say(YAML.ExplainPath(doc, "server.port", status)) END
```

`ExplainPath` makes the sentence for the user, with the line. The second one is for a `port:80` below `server:`, which YAML reads as a
text, since a space is missing:

```
line 2, column 3: server.port is a string, which is not the type that is wanted here
line 1, column 1: server is a string, not a map; is a space missing after a colon in it?
```

In brackets a colon needs a blank too: `{port:80}` is the key `port:80` with a null, as the specification wants it, and no error. So
`port` is `Missing`, and a program goes on with its default. Write `{port: 80}`.

- **`Missing`**: there is no such key or position, also below a null, such as a `server:` with nothing under it.
- **`WrongType`**: the setting is there and wrong. Tell the user. No value is turned into another type: `GetText` of
  `version: 1.10` is `WrongType`, and `GetSource` gives the text `1.10`, as the file has it.
- **`Overflow`**: `GetInt` of an integer that does not fit in 64 bits, or `GetReal` of a number beyond the largest `REAL`, such
  as `1e999`. Infinity comes only from `.inf`. `GetReal` takes an integer of any size and gives the nearest `REAL`.
- **`InvalidPath`**: the path in your program is not written correctly.

`IntOr`, `RealOr`, `BoolOr` and `TextOr` need no variable and give the value or your default. The path comes first and then the
default. They give the default for `Missing`, `WrongType` and `Overflow`, so nobody hears of a wrong type. **A path that is not
written correctly stops the program**, because the default would look like missing data. For a path from outside the program take
`GetInt` and its sisters.

A path is keys with dots between them, and `[2]` is a position in an array, from 0. **A key that has anything else than ASCII
letters, digits, `-` and `_` goes in quotes**, whether the file has quotes or not:

| Path | Finds |
| --- | --- |
| `server.port` | `port` in `server` |
| `routes[0].path` | `path` in the first element of `routes` |
| `hosts.'a.example'.port` | `port` in `a.example` in `hosts` |
| `ports.8080` | the key `8080`, named as the file writes it |
| `''` | the empty key |
| *(empty)* | the value itself |

For a key that comes from elsewhere, `Quote` adds the quotes if it needs them: `"hosts." + YAML.Quote(name) + ".port"`.

`Next` walks through a map or an array in the order of the file, as in the program above. `Count` says how many values there are,
`Kind` and `KindName` what a value is, `Key` its key, and `Path`, `Line` and `Column` where it is. The place is that of the key, or
of the value itself in an array.

## Tell the user what is wrong

`YAML.Explain(err)` is one sentence with the place, and with the file if there is one:

```
config.yaml, line 4, column 1: a tab cannot indent a line; use spaces
line 3, column 3: this line is indented by 2 spaces, but the entries above that it can belong to have 0 or 4
line 2, column 7: a space is missing after this colon
line 9, column 1: the key server.port is already defined on line 3
```

It can name keys and files, but never repeats any part of a value, since that could be a secret. It goes into a log as it is. The same
holds for `ExplainPath`, which is for a value that is there but of the wrong type.

| Status | Meaning |
| --- | --- |
| `Syntax` | This is not YAML 1.2 |
| `Unsupported` | This is YAML 1.2, but this library does not read it |
| `Duplicate` | A key is there twice |
| `ManyDocuments` | There is a second document. `ParseAll` reads it |
| `InvalidUTF8` | The bytes are not UTF-8 |
| `TooLarge` | Over one of the limits |
| `InvalidRange` | The limits themselves are out of range |
| `FileMissing`, `CannotRead` | There is no such file, or it cannot be read |
| `CannotWrite` | The file cannot be written. The old one is as it was |
| `NoSpace` | There is not enough memory |
| `InvalidState` | The calls of a Builder do not fit together, or there is no document to write |

## Limits

The limits protect a program that reads files from strangers. Start from `YAML.Defaults(limits)`, change what you need, and call
`ParseWithin`, `ParseBytesWithin`, `LoadFileWithin` or one of the three for streams. Going over one gives `TooLarge`.

| Field | Default | Highest | Counts |
| --- | --- | --- | --- |
| `bytes` | 16,777,216 | 1 GiB | the size of the input |
| `depth` | 100 | 1,000 | names and positions in the longest path |
| `entries` | 100,000 | 10,000,000 | values of every kind, also those from aliases |
| `aliased` | 10,000 | 10,000,000 | values that all aliases and merge keys together add. 0 refuses every alias |
| `aliasedBytes` | 1,048,576 | 1 GiB | bytes of UTF-8 in the texts, keys and numbers that they add |
| `text` | 16,777,216 | 1 GiB | bytes of UTF-8 in one text, key or number |
| `mergeKeys` | `FALSE` | | not a number: `TRUE` reads merge keys |

An alias is a copy of the value that its anchor names. What it adds is counted before anything is copied, so a "billion laughs" file
is refused at once. A long text behind many aliases is the same attack: a file of a megabyte would stand for gigabytes as soon as
somebody writes it. `aliasedBytes` refuses that too. If your own files repeat large texts through aliases, raise it: in memory the
copies share such a text, but **when the document is written, each alias is written out in full.**

## Merge keys

`<<` is a rule of YAML 1.1 that 1.2 no longer has. Files for docker-compose and many CI services use it. Without `mergeKeys` it is
refused, because as an ordinary key it would hide the settings that the file means to have.

```yaml
base: &base {image: demo, restart: always}
web:
  <<: *base
  image: other        # this one counts, wherever it stands
```

The value of a plain `<<` is a map or a list of maps, written there or named by aliases. The keys of the map itself win. In a list
an earlier map wins over a later one. The result has no `<<`: what is merged comes after the other keys, with the `Line` and
`Column` where it is written. Two `<<` in one map are a `Duplicate`. Every merged map counts towards `aliased` with all its values,
also with those that the map has already.

## Write a new file

A `Builder` makes a document call by call, as in the program above. The `Put` calls write a key and its value in a map. The `Add`
calls write an element of an array, the value after `AddKey`, or the whole document. `AddNumber` takes a number as you wrote it,
such as `1.10` or `0x1F`, and `AddValue` a value of another document.

A reader of YAML 1.1 takes the texts, and the numbers of `AddInt` and `AddReal`, for what they are here. That does not hold for a
number that keeps its form, from `AddNumber`, `AddValue` or a changed document: `012` is 10 there, and `0o17` and `1e3` are texts.

These calls give no status. `Finish(b, text, err)` gives the first mistake, with the number of the call and the map or array where
it was: `call 8, in routes[1].hosts: a key belongs only in a map`. `FinishValue` gives a document instead of a text. Either way the
Builder is empty after it.

A text stands without quotes only if no reader can take it for something else: `"no"`, `"1.0"`, `""`, `"- x"` and `"12:30"` get
double quotes. The key `<<` also gets a tag, `!!str "<<"`, since Ruby takes it for a merge key even in quotes. Several lines
become a literal text with `|`, unless something in them needs an escape.

`YAML.Limit(b, 1000000)` bounds the document at that many bytes. The call that goes beyond is then the first mistake, with
`TooLarge`.

## Change a file

```oberon
status := YAML.LoadFile("app.yaml", doc, err);
IF status = YAML.Ok THEN status := YAML.SetInt(doc, "server.port", 9000) END;
IF status = YAML.Ok THEN status := YAML.SaveFile("app.yaml", doc, err) END
```

- `SetText`, `SetInt`, `SetReal`, `SetBool`, `SetNull` and `Set` put a value at a path. A new key comes after the others. The
  position that `Count` gives adds to the end of an array. Maps and arrays that the path needs are made. `Remove` takes a value
  away.
- **Comments are not kept**, and an alias is written as the copy that it is.
- **Each call copies the document**, so use a `Builder` to make many changes. Other variables that hold it keep what they have.
- `SaveFile` writes with 2 spaces. It writes a new file and gives it the name of the old one when it is whole. So another program
  sees the old file or the new one, and a failure leaves the old one. **The new file can be read and written only by its owner**
  (mode 0600), whatever the rights of the old one were. If the path is a symbolic link, the link is replaced by the file.
- `Format(doc)` gives one line, `{name: demo, ports: [80, 443]}`, and `FormatIndented` the lines of a file. Numbers keep the
  text that they had.

## What it does not read

These give `Unsupported` at their place:

- A list or a map as a key.
- Keys with the same text and different types in one map, such as `1` and `"1"`: a path could not tell them apart. Equal values,
  such as `1` and `0x1`, are a `Duplicate`.
- An alias inside the value that it names.
- Tags other than those above. No tag ever makes an object.
- UTF-16 and UTF-32, `%YAML` with another major version than 1, and keys in base 8 or 16 beyond 64 bits. Files that say
  `%YAML 1.1` are read by the rules of 1.2.

Four things are read although the specification does not allow them, because many files have them and they have only one meaning:
the closing bracket in the column of its key, a line of blanks inside a text, `"\ud83d\udc1f"` as one character, and blanks after a
block text at the end of the file.

## What was checked

- 560 streams and 80 documents with merge keys against stored answers, and 125 changes against a model.
- A second reader, which follows the productions of the specification and shares no code with the library, on 500 streams from a
  seed in each run, a third of them damaged. Every value, type and refusal has to be the same, but for the four exceptions above.
- 272 streams and 80 texts of the Builder with the answers of libyaml 0.2.1 and Psych 3.1.0.
- Each limit at its last value and one beyond, and files made to be expensive.
- One document with 6,400 texts of 60 characters never takes more than five times as long as 64 with 100, to read, change, copy with aliases
  and write, nor with an anchor and a tag at each text. A hundred kinds of input that are made to be slow are compared in the same way, with
  a limit of four times. No test has a limit in seconds.

These tests ran on macOS on arm64 and on Linux on x86-64, with Oberon 1.2.0 and 1.3.1, with and without `-O`.

libyaml, which most other programs use, differs from YAML 1.2.2 in a dozen rules. It refuses `-<tab>a`, `%YAML 1.2`, an empty key as
in `: a`, and in brackets a text such as `a:b`, and accepts a value in brackets that is not indented. Such files are read here as
the specification says.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-yaml.git
cd oberon-yaml
gritpack sync
oberon run --member tests
oberon run --member tests/changes
oberon run --member tests/aligned
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Licence

MIT, see [LICENSE](LICENSE).
