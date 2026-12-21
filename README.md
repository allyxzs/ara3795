# Memory & Milestones Cycle Planner · ARA 3795

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans cycles over milestone calendars from your own span and cycle length: full cycles, total with buffer, end day-of-year and weeks (no live calendar sync).** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans cycles over milestone calendars from your own span and cycle length: full cycles, total with buffer, end day-of-year and weeks (no live calendar sync). The demo is offline and deterministic: same input, same output, every time.

- Span and cycle are your numbers: this tool does the arithmetic, it does not sync any calendar.
- Buffer days are part of the plan, not a failure of it; budget them honestly.
- End day-of-year here is a running count; wrap it with the date-offset tool for a real date.
- Intense rhythm multiplies the span; pick the variant before trusting the total.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:37950> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Span (days, your number)** = `365.0`
- **Cycle length (days)** = `30.0`
- **Buffer (days)** = `3.0`
- **Start day-of-year (1-366)** = `15.0`

Outputs:

- **Full cycles in span**: `12.17`
- **Total with buffer (days)**: `368.0`
- **End day-of-year (count)**: `383.0`
- **Total weeks**: `52.57`

```console
$ ./bin/ara3795 demo
Memory & Milestones Cycle Planner
{"agent": "ara3795", "name": "Memory & Milestones Cycle Planner", "inputs": [365.0, 30.0, 3.0, 15.0], "result": [12.17, 368.0, 383.0, 52.57]}
$ ./bin/ara3795 calculate 365.0 30.0 3.0 15.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3795","port":37950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a live clock: this agent has no calendar sync, no time-zone database and no live data - every span, cycle, offset and hour is a number you type, and the demo uses fixed dates (start day-of-year 15, hour 9) so results are deterministic offline. Date math is proleptic Gregorian-style counting for the stated model; real holidays, DST rules, historical calendars and astronomy need official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
