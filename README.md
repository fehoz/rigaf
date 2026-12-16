# rigaf

rigaf is a small TypeScript tool for array map on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

rigaf: compact json utility for array map (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about array map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/rigaf/releases) and [wiki](https://github.com/fehoz/rigaf/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Usage

```sh
npx rigaf input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/rigaf
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
rigaf: document 1: warn - a UTF-8 byte order mark before the first brace breaks many s
rigaf: document 2: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
rigaf: document 3: warn - duplicate object keys are legal per RFC 8259 but most parser
rigaf: document 4: ok - deeply nested arrays can exhaust a recursive parser's stack
rigaf: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
rigaf: document 6: ok - key order is not significant, so canonical output needs an e
rigaf: document 7: warn - a UTF-8 byte order mark before the first brace breaks many s
rigaf: document 8: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
