# tree-sitter-ruby

[![CI](https://github.com/grammar-grove/tree-sitter-ruby/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-ruby/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Ruby, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter/tree-sitter-ruby](https://github.com/tree-sitter/tree-sitter-ruby) and detached from its fork
network. It includes upstream pull request 282, the work of
[Magikdidi24/tree-sitter-ruby](https://github.com/Magikdidi24/tree-sitter-ruby). Upstream changes are merged in by hand;
the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- UTF-16 parses only when the host names the encoding to tree-sitter. Other encodings named by a magic comment, such
  as Shift_JIS, must be transcoded first: tree-sitter decodes only UTF-8, UTF-16 and what the host's decoder supplies.
- Heavily obfuscated programs, such as some entries under `sample/trick*` in the Ruby repository, leave `ERROR` nodes.
- Some invalid code parses without an error, for example `break` outside a loop. The grammar is not a validator, and
  rejecting such code risks rejecting valid code.
- Tree-sitter caps the scanner state at 1024 bytes. Past about 170 literals open at once, or about 1000 bytes of
  pending heredoc words, the state is dropped and the rest of the file parses wrongly. Local variable tracking, which
  decides whether `x +1` is an addition or a call, is dropped first.
- Many `=begin` lines with no closing `=end` take quadratic time: each one is retried up to the end of the file.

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
