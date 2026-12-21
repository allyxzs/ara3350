# Statistics & Averages Explorer · ARA 3350

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Explores data sets term by term: nth term, running sum, average and what comes next.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Explores data sets term by term: nth term, running sum, average and what comes next. The demo is offline and deterministic: same input, same output, every time.

- Write the first three terms by hand before trusting the formula.
- The average of an arithmetic run is the middle term — check it.
- A negative step turns growth into a countdown; try it.
- Scaling every term scales the sum by the same factor.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33500> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **First term** = `10.0`
- **Step between terms** = `1.0`
- **How many terms** = `10.0`
- **Scale factor** = `1.0`

Outputs:

- **Last term**: `19.0`
- **Sum of terms**: `145.0`
- **Average term**: `14.5`
- **Next term**: `20.0`

```console
$ ./bin/ara3350 demo
Statistics & Averages Explorer
{"agent": "ara3350", "name": "Statistics & Averages Explorer", "inputs": [10.0, 1.0, 10.0, 1.0], "result": [19.0, 145.0, 14.5, 20.0]}
$ ./bin/ara3350 calculate 10.0 1.0 10.0 1.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3350","port":33500}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
