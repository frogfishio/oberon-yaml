# Limits

What a user can set, and what it is for, is in the README under "Limits". This page gives the reason for each number that stands
in the code.

## defaults
- Value: 16777216, 100, 100000, 10000, 1048576
- Why: `Defaults` protects a program that reads files from strangers. A value takes two bytes in a file such as `[1,1,1]` and far
  more in memory while it is read, so `bytes` alone does not bound the memory: `entries` does. Raise it for larger files of your
  own. An alias needs four bytes and adds as many values as its anchor has, so `aliased` is lower: a "billion laughs" file ends
  there early. `aliasedBytes` stops a long text that is behind many aliases: one megabyte is a hundred bytes for each of the
  values that `aliased` allows, and a short file cannot become gigabytes when it is written. `depth` refuses what no person
  writes. The calls `...Within` take your own numbers.
- At the limit: `Parse`, `LoadFile` and the others give `TooLarge`, and `Explain` says which limit it was and where.

## deepest
- Value: 1000
- Why: reading, writing and changing a document call themselves for each level, on the stack of your program. A thousand is more
  than any person writes, and the tests write that many levels. `@oberon/toml` has the same number.
- At the limit: a higher `depth` in the limits gives `InvalidRange`. A Builder or a change that goes deeper gives `TooLarge`.

## most-values
- Value: 10000000
- Why: a document keeps the place of each value in fields of four bytes, and 10,000,000 values take 520 MB in them, and more while
  they are read.
- At the limit: a higher `entries` or `aliased` in the limits gives `InvalidRange`. A change that could go beyond gives
  `TooLarge`.

## one-gibibyte
- Value: 1073741824, 2147483648
- Why: a document keeps the places of its texts in fields of four bytes, which end at 4 GiB. An escape of two bytes such as `\L`
  can become three bytes of UTF-8, so a source of 1 GiB takes at most 1.5 GiB. Changes can add texts without end, so they stop at
  2 GiB.
- At the limit: a higher `bytes`, `text` or `aliasedBytes` in the limits gives `InvalidRange`. A Builder with a longer text, and a
  change after which the keys and texts of a document have more than 2 GiB, give `TooLarge`.

## width-of-a-key
- Value: 1000
- Why: YAML allows a key of 1,024 characters before its colon, with the quotes and escapes. The Builder stays a little below that.
- At the limit: a longer key is written after a `? `, which has no such limit. It reads back the same.

## length-of-a-name
- Value: 200
- Why: `Explain` puts keys and paths into its sentence, and those can come from a stranger. Without this a log could get a line of
  a megabyte.
- At the limit: the name is cut after 200 characters and `...` follows. The Error itself has the whole name.

## layout-of-a-node
- Value: 4, 8, 2147483648
- Why: a value is 52 bytes in fields of four, and a number or two places beside each other take 8. 2147483648 is the sign of a
  number that is put together from two fields.
- At the limit: nothing happens.

## blocks-for-copying
- Value: 64, 256, 512, 4096
- Why: bytes are gathered in an array and added to a value of type BYTES or STRING a block at a time, because adding them one by
  one copies the whole value each time. A change keeps texts of more than 64 bytes shared when several aliases have them. Shorter
  ones are copied, which is cheaper than to look for them. While a file is read, its texts and keys stand together in blocks of
  4096 bytes. With the heap of Oberon 1.2 thousands of values of type BYTES are slow, so with one for each text a file of 8,000 long
  texts took 42 seconds, and it takes 0.5.
- At the limit: nothing happens. The block is handed over and the next one begins.

## steps-to-the-right
- Value: 2
- Why: most YAML files indent by two spaces. `FormatIndented` takes another number.
- At the limit: nothing happens. It is the usual value, not a limit.

## fixed-by-the-standard
- Value: 2, 3, 4, 5, 32, 128, 160, 224, 240, 1024, 65534
- Why: YAML and UTF-8 fix them: 1,024 characters in a key before its colon, the two signs after `|` and `>`, the digits after
  `\u`, the five characters of `-.inf`, the bytes of one character and of a byte order mark, and the characters that may stand in
  a file.
- At the limit: a longer key without `?`, and a character outside them, are no YAML and give `Syntax`.
