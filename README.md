# Fashion Atlas · ARA 4899

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4899/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4899/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Fashion Atlas logo">

**Hub ara4899 Fashion Atlas: trilingual catalog of the 99 agents of the 48xx family with search and filters by theme and role.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Hub ara4899 Fashion Atlas: trilingual catalog of the 99 agents of the 48xx family with search and filters by theme and role. The demo is offline and deterministic: same input, same output, every time.

- Search by number, name, theme or role in any of the three languages; filters combine with the text search.
- 20 themes x 5 roles (Planner, Organizer, Chronicler, Guide, Curator), 99 agents ara4800-ara4898 plus this hub.
- Progress is information, not pressure: a slower sewing week is data for the plan, and rest for hands and eyes comes before speed to the fitting.
- Everything stays on this device: export a local JSON backup you control; nothing about your wardrobe, body measurements or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:48990> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Agents in the catalog** = `99.0`
- **Agents catalogued** = `99.0`
- **Agents reviewed per pass** = `20.0`
- **Review passes planned** = `5.0`

Outputs:

- **Agents still to catalogue**: `0.0`
- **Needed per pass**: `0.0`
- **Projected catalogued**: `99.0`
- **Catalogued share (%)**: `100.0`

```console
$ ./bin/ara4899 demo
Fashion Atlas
{"agent": "ara4899", "name": "Fashion Atlas", "inputs": [99.0, 99.0, 20.0, 5.0], "result": [0.0, 0.0, 99.0, 100.0]}
$ ./bin/ara4899 calculate 99.0 99.0 20.0 5.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4899","port":48990}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your wardrobe and body measurements never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and body measurements stay on this device only. Respect pattern and design copyright; use commercial patterns under their licence. 20 themes x 5 roles (Planner, Organizer, Chronicler, Guide, Curator), 99 agents ara4800-ara4898 plus this hub.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (48xx · Fashion, Textiles & Clothing).
