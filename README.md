# Tree Sitter Firebase Security Rules

A tree sitter grammar for
[Firebase Security Rules](https://firebase.google.com/docs/rules) language syntax.

## Development

```sh
just test       # lint + corpus tests + parse examples
just check      # full CI gate set (lint, generate diff, corpus, examples)
just bindings   # regenerate parser and wasm binding before a release
just bump       # bump the version across all manifests (just bump patch|minor|major|X.Y.Z)
just push       # run the pre-push release gate, then jj git push
```
