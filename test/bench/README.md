# Parse-rate benchmark

Manual diagnostic that parses a corpus of Firebase Security Rules (`.rules`)
files with the tree-sitter CLI and reports the percentage of files that parse
with **zero `ERROR` or `MISSING` nodes**, plus aggregate throughput
(bytes/ms). Not a CI gate: a locally runnable tool for gauging grammar
coverage against real code.

## Usage

```sh
./test/bench/bench.sh [dir-or-file...]
```

With no arguments it parses the default target `examples`. Directories are
searched recursively for `*.rules` files; explicit file paths are parsed
as-is.

Each file is parsed individually with `npx tree-sitter parse <file> --quiet
--time` and inspected for `ERROR`/`MISSING` nodes. The script prints:

- `parsed N/M = P%` — share of files with zero ERROR/MISSING nodes;
- total bytes, total parse time and aggregate throughput (bytes/ms);
- the list of dirty files with their error-node counts.

It requires `node_modules` and runs `npm install --no-audit --no-fund`
automatically if the `tree-sitter` CLI is missing.
