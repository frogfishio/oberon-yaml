# YAML · phase 7

Reserved package. Start with a deliberately narrow, bounded data-only profile grounded in [YAML 1.2.2](https://yaml.org/spec/1.2.2/). Publish the supported grammar alongside test vectors and report Unsupported on recognizable excluded syntax. No automatic object construction, external references, file loading or executable tags.

## Proposed pull API

```oberon
PROCEDURE Defaults*(VAR limits: Limits);
PROCEDURE Reset*(VAR scan: Scanner; limits: Limits): BOOLEAN;
PROCEDURE Next*(VAR scan: Scanner; src: ARRAY OF BYTE; VAR pos: INTEGER;
                limit: INTEGER; VAR scratch: ARRAY OF BYTE; VAR item: Event): INTEGER;
PROCEDURE Finish*(VAR scan: Scanner; VAR item: Event): INTEGER;
```

```oberon
Y.Defaults(limits); limits.maxDepth := 8;
ASSERT(Y.Reset(scan, limits));
code := Y.Next(scan, chunk, pos, used, scratch, item);
IF code = Y.Ready THEN Process(item, scratch) END
```

- [ ] Support one UTF-8 document, block mappings with scalar keys, sequences, comments, plain scalars and quoted single-line strings. Define indentation by space count, reject indentation tabs, and preserve quoted `#` and `:`. Start with explicit scalar text. No silent conversion of `on`, dates or leading-zero identifiers. Preserve duplicate key events for a separate checked document builder.
- [ ] Bound source to 1 MiB, physical lines and decoded scalar scratch to 4,096 bytes, nesting to 32 and total events to 65,536. Stage a line across input reads using IO.Lines and validate UTF-8. Retain only numeric positions in the scanner. Caller keeps scratch until the next token. Emit each pending block close separately before consuming the next line. Finish drains closes and returns End. No child document may outlive the arena used by an optional tree builder.
- [ ] Default both anchor and alias budgets to zero. Return AliasDisabled or Unsupported before expansion. A later opt-in graph reader must count anchors, aliases, expanded nodes and bytes separately, reject unresolved or cyclic references and cap total expansion before materialization.
- [ ] InvalidRange and ShortBuffer preserve progress. Latch BadIndent, Syntax, Unsupported, TooDeep, TooLong and AliasDisabled until reset. Report absolute byte, one-based line and column. Preserve the previous event on any stop.

## Exit tests

- [ ] Feed nested mappings and sequences with every CRLF split, a quoted colon, comments and final dedent without a newline. Verify 32 levels accepted and 33 refused before mutation. Exercise one-byte reads.
- [ ] Reject `a: &x [1]` and `b: *x` in the default profile. Check explicit custom tags, a tab-indented line and wrong dedent. Assert bounded memory even on repeated alias syntax. Run the same vectors on both builds.
- [ ] Defer flow collections, multiline scalar folding and chomping, schema inference, directives, multi-document streams and round-trip comments. Keep production dependencies at stdlib only.

## 024 · yaml · deployment loader

Load a deployment file with bounded aliases and depth.

Use Reset and Next on a deployment mapping containing replicas set to 2. Validate at the caller’s depth limit and one level beyond, treating 32 as an example only. Keep the default alias allowance zero. A repeated alias must produce Unsupported before expansion and leave the last deployment active. Catch charging depth only on mappings by nesting sequences too.

**Oberon Patterns.** Assess live prefix with this consumer. Use caller-selected limits for growth and separate portable fixture checks from provider and platform checks.
