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

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
