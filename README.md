# tree-sitter-djot

[![CI](https://github.com/grammar-grove/tree-sitter-djot/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-djot/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Djot, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [treeman/tree-sitter-djot](https://codeberg.org/treeman/tree-sitter-djot) at commit `531b9b04`, without its
history, which holds a copy of a GPL-licensed manual. Upstream changes are applied by hand, never merged; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## Known limitations

Djot has no invalid documents, but a few inputs still give an `ERROR` node or are slow.

- Some unbalanced brackets, braces or backticks in or right before a reference label (`[<a]:`, `[a]]{}`), and a few
  other combinations of unclosed markup seen only in random input. Which bracket closes which is only known at the end
  of the paragraph, and the parser cannot go back to read one as text.
- A span with a malformed attribute followed in the same paragraph by a span with a valid one (`[x]{k} [y]{.a}`), for
  the same reason.
- A raw inline format with anything else in its braces (`` `a`{=html #id} ``): `{=` commits to the format before the
  closing brace is seen.
- Parse time grows quadratically with the number of openers left unclosed in one paragraph (`_a _a _a ...`, the same
  for `[`, `{` spans and `:`), and with very long runs of them; every opener has to stay open until the paragraph ends.
  A thousand is quick, tens of thousands are not.
- At most 127 lists can be opened inside one another on one line, as an indent is one byte of scanner state.
- The tags query does not list headings or explicit ids: the heading `content` node ends after the line break and the
  `identifier` node keeps its `#`, and a tags query cannot trim a name.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
