<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-build-coordinator: Foreground CLI coordinating CUBRID builds and installations on Linux">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

`cubrid-build-coordinator` is a foreground Python CLI for CUBRID build directories and installations on Linux. It serializes builds, guards active installations during commands, and returns exit status **75** when a prefix is busy so compilation can finish and installation can be retried later.

For a deeper Korean background note on why each action exists, see [docs/overview.ko.md](docs/overview.ko.md).

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Workflow diagram showing CLI parsing, CMake preset and path validation, build and runtime flock locks, execution, busy exit 75 deferral, and lock owner inspection">
  </picture>
</p>

Every mutating action parses arguments and timeouts first, then checks CMake preset `binaryDir`, cached `CMAKE_INSTALL_PREFIX`, and `DESTDIR` against the locked `CUBRID_BUILD_DIR` and `CUBRID` paths before acquiring any lock. It acquires the build `flock` first for `configure` and `build`, and only acquires the runtime `flock` (after scanning `/proc` for active executables) for installation or runtime commands. Contention returns exit status **75** and invokes the owner inspector (`locks`) to report holding PIDs and retry commands without stopping running processes unless `--stop-runtime` is requested.

## Quickstart

```sh
uv sync --locked
uv run --locked cubrid-build-coordinator --help

# Install or refresh the global CLI (or browse recipes with `just --choose`)
just sync
cubrid-build-coordinator build-and-install
```

The package has no third-party runtime dependencies and supports Python 3.10+ (`.python-version` selects 3.14 for development). It requires Linux `/proc`, GNU `realpath`, and CMake; host runtime selection also requires Bash and `cub-workenv`.

## Actions

All actions except `locks` and `--help` require `PRESET_MODE`, `CUBRID_BUILD_DIR`, and `CUBRID`. Timeout arguments are non-negative integer seconds.

| Action | Behavior |
| --- | --- |
| `configure` | Configure the selected CMake preset under the build lock |
| `build` | Produce build artifacts under the build lock; do not install |
| `target TARGET` | Build a target under both locks after checking native processes |
| `build-and-install [SECONDS] [--stop-runtime]` | Build artifacts, then install; `--stop-runtime` explicitly stops the selected runtime first |
| `install [SECONDS]` | Install existing build output into an idle installation |
| `install-target TARGET [SECONDS]` | Build an installation target under both locks |
| `runtime [SECONDS] [--database NAME] -- COMMAND...` | Lock the installation, select the host environment, and supervise the command |
| `installation-use [SECONDS] [--database NAME] -- COMMAND...` | Supervise a command under the installation lock without host selection |
| `installation-delete [SECONDS]` | Require both locks, native inactivity, and deletion guards before removing the prefix |
| `locks [--all] [--json]` | Inspect lock owners without creating or acquiring locks |

Stages follow `configure` -> `build` -> `install`. `build-and-install` combines the last two while keeping configuration explicit, so `build` can finish while CUBRID is running and `install` can copy those artifacts later without rebuilding.

Retired command names return usage errors with replacement guidance: `compile` -> `build`, `build` -> `build-and-install`, and `stop-and-build` -> `build-and-install --stop-runtime`. Update this coordinator and companion `my-cubrid` recipes together.

Timeouts and exit statuses:

- Build-lock wait defaults to 600s (`CUBRID_BUILD_LOCK_TIMEOUT`).
- Runtime-lock wait defaults to 300s (`CUBRID_RUNTIME_LOCK_TIMEOUT`).
- Ordinary full and partial installations wait **0** seconds by default regardless of `CUBRID_RUNTIME_LOCK_TIMEOUT`. `build-and-install --stop-runtime` uses the runtime default unless overridden.
- Timeouts limit lock acquisition or idle waits, not compilation or command execution. Optional timeouts precede `--database`, all arguments are checked before locking, and arguments after `--` are never shell-expanded.
- Exit statuses: `0` success, `64` usage/path error, `75` busy/contention, `128 + signal` signal termination, `1` launch failure or unknown inspector state, `2` inspector argument error. Child and selection failures keep their own exit status.

```sh
cubrid-build-coordinator build-and-install
# If compilation succeeds but installation returns 75:
cubrid-build-coordinator install
cubrid-build-coordinator runtime 300 --database example -- csql -S -u dba example
cubrid-build-coordinator installation-use 300 -- ctest --test-dir "$CUBRID_BUILD_DIR"
cubrid-build-coordinator locks --all --json
```

## Target validation and failure reports

Before configuring or building, the coordinator resolves the selected preset `binaryDir` and compares it with `CUBRID_BUILD_DIR`. Target actions also compare cached `CMAKE_INSTALL_PREFIX` with `CUBRID`. Mismatches and missing or unsupported path definitions return **64** with both paths and the required correction. Full installs use the canonical locked build and installation paths even after host environment selection.

Path guards reject:

- Non-empty [DESTDIR](https://cmake.org/cmake/help/latest/envvar/DESTDIR.html) (including target preset environments) during install actions.
- Cached [CMAKE_STAGING_PREFIX](https://cmake.org/cmake/help/latest/variable/CMAKE_STAGING_PREFIX.html) outside the locked installation.
- Native tool options that override build directories/files, supply `DESTDIR`, or use macro values that could hide path overrides.

The resolver reads project/user presets, includes, inheritance, and path macros without invoking CMake, following [CMake preset path rules](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html). Inherited `${fileDir}` values from another preset directory are rejected because CMake versions disagree on them; use `${sourceDir}` or an absolute path instead. Prefix checks cover conventional CMake install targets and cannot inspect every custom script or absolute install destination. Direct edits to preset files and filesystem aliases still require caller coordination.

Failure output on stderr reports the action, reason, and exit status. Child failures add the execution phase and command while redacting common credential options and inline shell/Python/SQL code. Signal failures name the signal, and child output stays on original streams. Busy reports keep the requested action in retry guidance (`install` after a completed build in `build-and-install`). Stop failures list attempted commands and warn that services may stay stopped. Install failures warn of possible partial changes without automatic rollback or restart.

## Ownership and limits

Locks keep the Bash namespace, SHA-256 filesystem-byte keys, and exclusive Linux `flock` semantics:

```text
${XDG_RUNTIME_DIR:-/tmp}/cubrid-dev-locks-${UID}/
    build-<SHA256 of realpath -m CUBRID_BUILD_DIR>.lock
    runtime-<SHA256 of realpath -m CUBRID>.lock
```

Bash strips trailing newline bytes from canonical paths before hashing; Python keeps that key quirk for mixed callers while using complete canonical paths for filesystem operations.

- The coordinator acquires the build lock first and holds it through installation waits. Its foreground supervisor owns non-inheritable descriptors and waits through child cleanup.
- `TERM`, `INT`, and `HUP` are forwarded to the immediate child only (not a process tree). Forced supervisor termination cannot guarantee cleanup ordering.
- Native executable scanning supplements cooperative locks; it cannot exclude concurrent direct launches or processes that only map shared libraries. Permissions and PID namespaces limit visibility, and separate users or runtime directories do not share locks. Lock files remain after release; deleting a lock path can split callers across inodes.
- `cub-workenv` owns initialization, selection, configuration, and database registration. The Bash adapter evaluates emitted shell code and captures the environment over a separate descriptor. A selected installation must match the locked path; builds and installs never initialize databases, and database-name checks verify registration only.
- Ordinary builds never stop processes. `build-and-install --stop-runtime` stops registered servers, service, and broker, then waits up to 30 seconds without forced kills or automatic restart.
- `installation-delete` refuses prefixes containing cwd, home, the build directory, or regular `*_vinf`/`*_lgat` files (checking both lexical and canonical aliases). It does not inventory external database storage. JDK destination adjustment and installation can leave partial changes on failure.

## Installation details

Run `just sync` (`just install` is an alias) to install or refresh an independent CLI with `uv tool install --reinstall .` that runs without the source checkout or its `.venv`. Rerun `just sync` after source edits even when the version stays unchanged; use `uv run --locked cubrid-build-coordinator` when developing against the checkout.

- Executable directory: managed by `uv` (normally `~/.local/bin`). Inspect with `uv tool dir --bin`, override with `UV_TOOL_BIN_DIR` (replaces `CUBRID_BUILD_COORDINATOR_BIN_DIR`), run `uv tool update-shell` if missing from `PATH`, and remove with `uv tool uninstall cubrid-build-coordinator`.
- Legacy symlink migration: if the first sync fails with `Executable already exists`, inspect `readlink -f "$(uv tool dir --bin)/cubrid-build-coordinator"`. If it points into this checkout's `bin/` or `.venv/bin/`, migrate once with `uv tool install --reinstall --force .`.
- Daily updater: `daily-update-cubrid /path/to/cubrid-build-coordinator` updates this tool alone (`my-cubrid` also includes it by default).
- Existing `my-cubrid` recipes call an `exec` shim at `bin/cubrid-build-coordinator.sh` with no fallback. Set `CUBRID_BUILD_COORDINATOR_CLI` to this checkout's absolute launcher path when testing candidates.

## Development and license

Run `just test` for the Python acceptance and imported baseline suites, `just test-bash` for the unchanged Bash baseline fixtures, `just setup` for `uv sync --locked`, and `just build` for `uv build` (outputs under `dist/`). CI runs `uv` on Python 3.10 and 3.14. See [docs/verification.md](docs/verification.md) for extraction checks; optional shared-recipe checks read `MY_CUBRID_UNDER_TEST`.

The implementation separates action policy, locks, process supervision, workenv adaptation, and owner inspection. GNU `realpath -m -z` remains the canonicalization authority (including missing components and symlink loops), while Python handles `flock` and SHA-256 directly without requiring external `flock` or `sha256sum` binaries. Owner JSON keeps schema version 1 and credential redaction. The inspector and baseline fixtures originate from `vimkim/my-cubrid` at `601223548ef761e46bd407fb1eaf20dd050f9a1d`.

No `LICENSE` file is currently present in this repository.
