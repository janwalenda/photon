# Building and debugging Photon

This page explains how to build Photon from source, run the dev build, run the specs and
debug the main and renderer processes.

Photon is currently built and tested on **macOS arm64** only (locally and in CI). The scripts
still contain the Linux and Windows paths from Atom, but nobody has checked them.

## Requirements

- Node 24 (see `.nvmrc`; with nvm: `nvm use`)
- Python 3.10 or newer (for `node-gyp`)
- Xcode command line tools (`xcode-select --install`)
- git

### Terminals inside VS Code and Cursor

VS Code and Cursor set `ELECTRON_RUN_AS_NODE=1` in their integrated terminals. With that
variable set, the Electron binary starts as plain Node and Photon does not open. Run the app,
`script/bootstrap` and the specs without it:

```sh
env -u ELECTRON_RUN_AS_NODE <command>
```

The configurations in `.vscode/launch.json` remove the variable on their own.

## Building

```sh
script/bootstrap   # installs dependencies and builds native modules for Electron
script/build       # creates out/Atom Dev.app
```

- `script/bootstrap` installs the dependencies of the repository, `script/`, `apm/` and the
  bundled packages, and builds native modules against Photon's Electron version. Run it again
  after every pull that changes `package.json` or `package-lock.json`. In dev mode the app
  loads the modules from the repository's `node_modules`, not from the build, so an
  outdated `node_modules` breaks the dev build (for example `Cannot find module '@atom/nsfw'`).
- `script/build` bootstraps first and then packages the app. `script/build --no-bootstrap`
  skips that step. `script/clean` removes the dependencies and build output.
- The app is still called `Atom Dev.app` until the rebrand (#3) is done.

## Running the dev build

```sh
env -u ELECTRON_RUN_AS_NODE "out/Atom Dev.app/Contents/MacOS/Atom Dev" \
  --dev --foreground --resource-path="$PWD"
```

- `--resource-path` (`-r`) makes the app load `src/`, `static/` and the rest of the source
  from this repository instead of the copy in the app bundle. Changes to the source only
  need a restart or **Developer → Reload Window** (`ctrl-alt-cmd-l`), not a new build.
  Rebuild only after changes to `package.json`, native modules or the build scripts.
- `--dev` (`-d`) opens dev-mode windows and loads packages from `~/.atom/dev/packages`.
- `--foreground` (`-f`) keeps the process attached to the terminal, so logs show up there.
- `--safe` starts without community packages.
- `ATOM_HOME` sets the configuration folder (default `~/.atom`). Point it to an empty folder
  to test with a clean configuration.

The binary with `--help` lists all options.

## Running specs

```sh
env -u ELECTRON_RUN_AS_NODE script/test --core-main      # main process (Mocha)
env -u ELECTRON_RUN_AS_NODE script/test --core-renderer  # renderer (Jasmine)
env -u ELECTRON_RUN_AS_NODE script/test --package        # bundled packages
```

`script/test` needs a build in `out/` and gives every suite its own temporary `ATOM_HOME`.

A single spec file runs directly with the dev build:

```sh
# renderer spec (spec/*-spec.js, *-spec.coffee)
env -u ELECTRON_RUN_AS_NODE ATOM_HOME=/tmp/photon-spec-home \
  "out/Atom Dev.app/Contents/MacOS/Atom Dev" --resource-path="$PWD" --test spec/text-utils-spec.js

# main-process spec (spec/main-process/*.test.js)
env -u ELECTRON_RUN_AS_NODE ATOM_HOME=/tmp/photon-spec-home \
  "out/Atom Dev.app/Contents/MacOS/Atom Dev" --resource-path="$PWD" --test --main-process \
  spec/main-process/parse-command-line.test.js
```

In a dev window with the repository open, **Developer → Run Package Specs**
(`cmd-alt-ctrl-p`) opens the specs of the project in a separate spec window. That window has
its own DevTools, so it is the easiest way to debug renderer specs.

## Debugging

Photon has two kinds of processes:

- the **main process** (`src/main-process/`): starts the app, manages windows, menus and
  files. Debug it with the Node inspector (`--inspect`, `--inspect-brk`).
- one **renderer process** per window (`src/` outside `main-process/`, `static/`, packages):
  the editor itself. Debug it with Chrome DevTools or VS Code via `--remote-debugging-port`.

### VS Code

`.vscode/launch.json` contains these configurations (Run and Debug view, `F5`):

| Configuration                                   | What it does                                                                                                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Photon: Main process`                          | Starts the dev build with `--inspect-brk=9231` and attaches. Breakpoints in `src/main-process/` work from the first line on. Also opens port 9223 for the renderer. |
| `Photon: Attach to renderer`                    | Attaches to the editor window on port 9223 (needs a running `Photon: Main process`).                                                                                |
| `Photon: Main + renderer`                       | Both at once. Stopping one stops both.                                                                                                                              |
| `Spec: main process (current file)`             | Runs the open `spec/main-process/*.test.js` with the debugger attached.                                                                                             |
| `Spec: renderer (current file, no breakpoints)` | Runs the open renderer spec and shows the output in the Debug Console. For breakpoints in renderer specs, use the spec window (see "Running specs").                |

The specs use `out/atom-home-spec` as `ATOM_HOME`, so they do not touch your `~/.atom`.

All configurations need `out/Atom Dev.app` (`script/build`) and an up-to-date `node_modules`
(`script/bootstrap`).

### DevTools in the app

- **Developer → Toggle Developer Tools** (`alt-cmd-i`) opens Chrome DevTools for the current
  window: console, sources with breakpoints, profiler, memory.
- In the DevTools console, `atom` is the global environment, for example
  `atom.workspace.getActiveTextEditor()`.
- **Developer → Reload Window** (`ctrl-alt-cmd-l`) reloads the window with the current source.

### Chrome or another inspector, without VS Code

```sh
env -u ELECTRON_RUN_AS_NODE "out/Atom Dev.app/Contents/MacOS/Atom Dev" \
  --dev --foreground --resource-path="$PWD" --inspect=9231 --remote-debugging-port=9223
```

- Main process: open `chrome://inspect` in Chrome, add `127.0.0.1:9231` under **Configure**,
  then click **inspect** on the target. Use `--inspect-brk=9231` to stop on the first line.
- Renderer: add `127.0.0.1:9223` in the same place, or open `http://127.0.0.1:9223/json/list`
  for the list of windows.

Use `127.0.0.1`, not `localhost`: the inspector listens on IPv4 only, and `localhost` may
resolve to `::1` and reach another process there.

### Logs and profiling

- With `--foreground` the main process logs to the terminal. `--enable-electron-logging` adds
  Electron's low-level logs. When running specs, `--log-file <path>` writes their output to a
  file.
- `--profile-startup` records a CPU profile of startup.
- [native-profiling.md](./native-profiling.md) describes profiling the renderer with
  Instruments on macOS.
