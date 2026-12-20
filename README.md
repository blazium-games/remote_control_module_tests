# Remote Control Module Tests

<p align="center"><img src=".github/readme/card.png" width="100%" alt="Remote Control module tests for Blazium Engine"></p>

**Remote Control:** A localhost HTTP API that blazium-cli uses to check, command and script a running editor (port 6508).

Main classes: `RemoteControlServer`, `RemoteControlRegistry`.

## Watch it run

<a href="https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-remote-control-walkthrough.mp4"><img src=".github/readme/results.png" width="100%" alt="The Remote Control tests running on Blazium 0.9.83"></a>

Recorded on 2026-12-19 with the released Blazium 0.9.83 editor for Windows (Godot 4.8 line): **8 tests run, 54 checks passing, 1 failing.** [Watch the walkthrough](https://github.com/blazium-games/blazium-assets/blob/main/Marketing/Videos/modules/module-remote-control-walkthrough.mp4) (28 s). It shows the test files, the code of one test and the real run, with nothing typed by hand.

> **Known issue:** One assert fails on 0.9.83: `Server starts stopped` in `test_001_lifecycle`, because the server was already running when the test began. The rest pass.

Run the same tests yourself from this folder. The [Blazium CLI](https://blazium.app/download/cli) downloads the exact editor version and gives you its path, so you test on the same build as the recording:

```bash
blazium-cli install 0.9.83
"$(blazium-cli editors path 0.9.83)" --headless --path . -s run_tests.gd
```

In PowerShell:

```powershell
blazium-cli install 0.9.83
& (blazium-cli editors path 0.9.83) --headless --path . -s run_tests.gd
```

To try another build, install it by version number (`blazium-cli install <version>`) and pass that number to `editors path`. `blazium-cli editors` lists what you have installed.

Autowork test suite for the Blazium **remote_control** module (localhost HTTP API for CLI↔editor control).

## Features

- Fully integrated with the native C++ **Autowork** testing framework
- Headless execution of lifecycle, health/status, exec, command list, and gated eval tests
- Optional Luau eval coverage when the editor is built with `luau_module` (otherwise those cases are skipped/`pending`)

## Requirements

Build or use a Blazium editor with:

- `module_remote_control_enabled=yes`
- `module_httpserver_enabled=yes`
- `module_autowork_enabled=yes`
- `module_luau_module_enabled=yes` (optional; needed for Luau eval asserts)

## Running tests

With `blazium` on your `PATH`:

```bash
blazium --headless --path . -s run_tests.gd
```

Or via the helper script (Windows PowerShell):

```powershell
.\tools\validate_all.ps1
.\tools\validate_all.ps1 -Editor "C:\path\to\blazium.exe"
```

`validate_all.ps1` prefers `blazium` on `PATH`, then optional sibling build paths under `..\blazium\bin\` for local development.

## What is covered

| Test | Focus |
| --- | --- |
| `test_001` | Server start/stop lifecycle |
| `test_002` | `GET /v1/health` and `/v1/status` |
| `test_003` | `POST /v1/exec` ping |
| `test_004` | `GET /v1/commands` |
| `test_005` | Gated eval + `language: gdscript` |
| `test_006` | `language: luau` (skipped without `LuaState`) |

## License

MIT — see [LICENSE](LICENSE).
