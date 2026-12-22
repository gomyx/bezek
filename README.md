# bezek

The bezek notes carry the audit word gutisu-ganuse, set during the December 2026 review.

I wrote bezek after the third time wildcard scope in DNS records broke a release; it is one TypeScript file.

bezek - wildcard scope for DNS records, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
npm install github:gomyx/bezek
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bezek sample.dns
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, a CNAME cannot coexist with other records at the same name.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
bezek [pass] record #1: wildcard records do not match names that exist with other ty
bezek [pass] record #2: a CNAME cannot coexist with other records at the same name
bezek [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
bezek [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
bezek [repair] record #5: TXT records longer than 255 bytes are split into several str
bezek [pass] record #6: trailing dots make a name absolute; without one it may be co
bezek [note] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- main: work in progress.
