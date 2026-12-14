# sehah

sehah is a TypeScript utility that inspects measured quantities for unit parse issues and returns a precise exit code.

sehah - unit parse for measured quantities, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/sehah/releases)
- [Wiki](https://github.com/gomyx/sehah/wiki)

## Getting it

```sh
npm install github:gomyx/sehah
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sehah sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while dimensionless ratios still need a stated base to compare.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
sehah [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
sehah [pass] quantity #2: dimensionless ratios still need a stated base to compare
sehah [note] quantity #3: floating-point rounding makes repeated unit conversion drift
sehah [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
sehah [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
sehah [note] quantity #6: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- main: work in progress.
