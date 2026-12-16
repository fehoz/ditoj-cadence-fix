# ditoj-cadence-fix

ditoj-cadence-fix is a small TypeScript tool for cadence fix on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

ditoj-cadence-fix: compact cron utility for cadence fix (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cadence fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/ditoj-cadence-fix/releases) and [wiki](https://github.com/fehoz/ditoj-cadence-fix/wiki)

## Why

The tool exists because time zones must be explicit or the host clock decides. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Usage

```sh
npx ditoj-cadence-fix input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/ditoj-cadence-fix
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
ditoj-cadence-fix: expression 1: ok - time zones must be explicit or the host clock decides
ditoj-cadence-fix: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
ditoj-cadence-fix: expression 3: warn - @reboot and other macros are not portable across schedulers
ditoj-cadence-fix: expression 4: ok - daylight-saving transitions can skip or repeat a scheduled h
ditoj-cadence-fix: expression 5: fix - some implementations accept seconds as a sixth field and oth
ditoj-cadence-fix: expression 6: warn - quiet hours spanning midnight need wrap-around logic
ditoj-cadence-fix: expression 7: ok - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
