# repup-cname-stats

repup-cname-stats is a TypeScript utility that inspects DNS records for cname stats issues and returns a precise exit code.

repup-cname-stats - cname stats for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cname stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/repup-cname-stats/releases) and [wiki](https://github.com/gomyx/repup-cname-stats/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:gomyx/repup-cname-stats
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx repup-cname-stats sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
repup-cname-stats [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
repup-cname-stats [pass] record #2: wildcard records do not match names that exist with other ty
repup-cname-stats [repair] record #3: a CNAME cannot coexist with other records at the same name
repup-cname-stats [repair] record #4: trailing dots make a name absolute; without one it may be co
repup-cname-stats [note] record #5: TXT records longer than 255 bytes are split into several str
repup-cname-stats [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
repup-cname-stats [note] record #7: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
