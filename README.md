# zusul

zusul is a small TypeScript tool for path count on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

zusul: compact json utility for path count (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about path count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zusul/releases) and [wiki](https://github.com/fehoz/zusul/wiki)

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Usage

```sh
npx zusul input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/zusul
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
zusul: document 1: warn - deeply nested arrays can exhaust a recursive parser's stack
zusul: document 2: fix - duplicate object keys are legal per RFC 8259 but most parser
zusul: document 3: ok - key order is not significant, so canonical output needs an e
zusul: document 4: warn - NaN and Infinity are not valid JSON even though JavaScript c
zusul: document 5: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
zusul: document 6: warn - a UTF-8 byte order mark before the first brace breaks many s
zusul: document 7: ok - deeply nested arrays can exhaust a recursive parser's stack
zusul: document 8: warn - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
