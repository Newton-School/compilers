# compilers — Newton School fork

Base Docker image that ships every language toolchain Judge0 executes
student submissions in. Built downstream as `judge0/compilers:1.4.0` (the
upstream artifact) and `newtonschool/judge0-newton-compiler:<git-sha>`
(Newton's modernised + trimmed artifact, label `0.42`, which is what
`Newton-School/judge0` actually consumes, pinned by commit SHA).

## What's in the image

GCC 9.5 (C/C++), Java 21, Kotlin 2.3.21, Scala 3.8.3, Python 3.13 + 3.12 ML,
Ruby 3.3.6, Node 22 + TypeScript, Go 1.23, Rust 1.83, R 4.5, Bash 5.2,
NASM (amd64-only), FreeBASIC (amd64-only), SQLite, MARS, nand2tetris,
Icarus Verilog 13.0, Mono 6.12 + .NET 7 + .NET 8 (C# lanes),
CircuitRun Arduino Uno and ESP32-S3 Arduino C++ (patched Espressif QEMU;
the ESP32-S3 with simulated Wi-Fi and BLE),
isolate v2,
man-db (`man` for the Bash lane),
flex 2.6 + bison 3.8 (`lex` / `yacc`, libfl + liby — compiler-design lab),
Foundry 1.10.1 (`forge`, `cast`, `anvil`) + solc 0.8.39, forge-std 1.17.0 and
OpenZeppelin Contracts 5.7.0 sources, ethers 6.17.0, jq (Solidity).

Plain text (judge0 id 43) needs no toolchain — handled judge0-side.

**Operational notes:**

- **GCC pinned to 9.5.0 only.** GCC 14 was archived in 0.28; ids 3003/3004 in
  judge0 (`Newton-School/judge0`) live in `archived.rb`. The lenient flags on
  ids 50/54 keep legacy student code compiling on the 9.x diagnostic surface.
- **`gfortran` is not in the image.** GCC builds use `--enable-languages=c,c++`
  only, since Fortran (id 59) was archived in 0.27.
- **nand2tetris-web-ide is pinned to a commit SHA** (`NAND2TETRIS_REF`). The
  repo is Newton-owned and public — any accidental push to its default branch
  would otherwise change image behaviour on the next rebuild. Bumping the pin
  is intentional.
- **Kotlin/Scala live in Tier 4** alongside the JDK. `kotlinc` / `kotlin` /
  `scalac` / `scala` are symlinked into `/usr/local/bin`; versioned install
  dirs at `/usr/local/kotlin-2.3.21` and `/usr/local/scala-3.8.3`.
- **Icarus Verilog lives in Tier 11** (added in 0.29, below the pip ML
  layer) — pure C/C++ source build, no per-arch branching. Backs judge0
  language id 3005. Build deps (autoconf/gperf/flex/bison) are installed
  and purged in the same RUN — which is why flex/bison need Tier 15 (below
  and pitfall #12).
- **C# / .NET lives in Tier 12** (added in 0.30, retuned in 0.32, W^X
  workaround added in 0.33). Mono 6.12.0.122 is a from-source build into
  `/usr/local/mono-<ver>` (legacy `.NET Framework 4.7`-era compat); .NET
  7.0.400 (hiring courses target net7.0) and .NET 8.0.302 SDKs install
  side-by-side into `/usr/local/dotnet-sdk` via the official
  `dotnet-install.sh`, with `DOTNET_ROOT` set and
  `DOTNET_MULTILEVEL_LOOKUP=0`. Telemetry/first-run noise suppressed via
  `DOTNET_NOLOGO=1`, `DOTNET_CLI_TELEMETRY_OPTOUT=1`,
  `DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1` in the same ENV. Per-test SDK
  selection is via a `global.json` (`rollForward: disable`). `mono`,
  `mcs`, and `dotnet` are symlinked into `/usr/local/bin`.
- **`DOTNET_EnableWriteXorExecute=0` is intentional** (added in 0.33).
  .NET 6+ on Linux uses a W^X double-mapped JIT code allocator that
  calls `memfd_create` + `ftruncate` to a reservation derived from host
  RAM. On large-RAM hosts (EC2 prod) the reservation exceeds isolate's
  `RLIMIT_FSIZE` (capped at ~1-2 GiB by Judge0's `MAX_MAX_FILE_SIZE`),
  causing `ftruncate` to fail with EFBIG → SIGXFSZ → dotnet dies during
  runtime init, before any user-visible output. Diagnostic fingerprint:
  `exit 153` (= 128 + 25) with zero stdout/stderr on compile. Disabling
  W^X uses a single RWX mapping instead — fine inside isolate which
  already provides the security boundary. Judge0's `IsolateJob` must
  propagate this env via `-E DOTNET_EnableWriteXorExecute` (isolate
  strips env by default).
- **`man` lives in Tier 14** (added in 0.37). Only the *reader* is
  installed: bookworm already ships ~978 man pages under `/usr/share/man`
  (the old Docker `dpkg` `path-exclude` for `/usr/share/man` is gone), so
  `man-db` + `groff-base` is ~8 MB. Two gotchas are baked into the layer:
  the man-db config on bookworm is `/etc/manpath.config`, **not**
  `/etc/man_db.conf` (`sed -i` on the latter exits 2 and fails the build);
  and the mandb index is relocated from `/var/cache/man` to
  `/usr/local/var/cache/man` because isolate mounts `/usr` and `/etc` but
  **not** `/var` — left at the default, `man` still works but
  `whatis`/`apropos` silently degrade to "nothing appropriate". `bash.1`
  from the source-built prefix is symlinked into `/usr/local/share/man`,
  which already sorts ahead of `/usr/share/man`, so `man bash` shows 5.2.37
  rather than Debian's packaged 5.2.15. Needs no judge0-side change: with no
  TTY man-db pipes through `cat` itself, so there is no env to propagate.
- **CircuitRun lives in Tier 13** as a digest-pinned Docker Hub dist-image artifact.
  The compiler image mounts `/opt/circuitrun/dist` from `CIRCUITRUN_DIST_IMAGE`
  and runs its `install.sh`; do not copy a full standalone worker image here.
  The profile is `arduino-uno-esp32-s3-arduino-cpp`: Arduino Uno (judge0
  id 3009) and ESP32-S3 DevKitC-1 (id 3011), both Arduino C++. The
  ESP32-S3 runs on the dist's patched QEMU
  (`/usr/local/share/circuitrun/qemu`), which links `libgcrypt20`,
  `libglib2.0-0`, `libseccomp2` and `zlib1g`; Tier 13 installs them
  (`apt-mark manual`'d) and checks that `qemu-system-xtensa --version`
  runs. On arm64 the 0.41 dist image is 840 MB (`docker image inspect`) and
  258 MB as a gzipped `docker save`, against 0.40's 833 MB and 256 MB; the
  Uno-only dist installed 347 MB. Tier 13 also asserts the ESP32 Arduino
  core holds only the ESP32-S3's two tools dirs (`esp-x32`,
  `esp32s3-libs`) and that the classic-ESP32 ESP-IDF and Pico SDK pieces
  are absent. From 0.41 the
  ESP32-S3 has simulated Wi-Fi and BLE: a sketch that uses the radio links
  the dist's radio stub in place of Espressif's closed Wi-Fi and BLE
  libraries, and a run can write a `network.json` asset. Tier 13 asserts
  the stub's `radio/plain` and `radio/keep` archives
  (`libcircuitrun_radio.a`) and the `lib<name>.a` archives of the core's
  WiFi, Network, HTTPClient, WebServer, ESPmDNS, BLE, NetworkClientSecure,
  FS and Hash and of PubSubClient 2.8, all under
  `/usr/local/share/circuitrun/arduino-prebuilt/esp32-s3`. ArduinoJson
  7.4.3 is header-only, so it has no archive and Tier 13 checks
  `esp32s3/Arduino/libraries/ArduinoJson/src/ArduinoJson.h` instead.
- **Tier 15 owns flex/bison/m4/libfl** (added in 0.39; liby too). It backs
  judge0 language id 3010 (C + Lex/Yacc, the compiler-design lab): apt
  `flex bison libfl-dev libbison-dev m4`, `apt-mark manual`'d. Tier 0 also
  lists flex/bison, but Tier 11 purges them, so every image from 0.29 to
  0.38 shipped with no `flex`/`bison`/`lex`/`yacc`, and libfl-dev /
  libbison-dev had never been installed. The fix is the appended tier, not
  an edit to Tier 11's purge list (that would rebuild Tiers 11-14, ~950 MB
  of layers; Tier 15 is ~3.4 MB compressed). Debian versions are not
  pinned (a bookworm security update would break the build); the RUN
  asserts the series instead (`FLEX_SERIES=2.6`, `BISON_SERIES=3.8`),
  plus `lex` → `flex`, `yacc` → `bison.yacc` (= `bison -y`), the bison
  skeletons dir and `m4`, and self-tests a lex-only program linked with
  `-lfl` and a yacc program linked with `-ly` using
  `/usr/local/gcc-9.5.0/bin/gcc` — the absolute path judge0's 3010 build
  step uses (bare `gcc` is Debian's 12.2). `-lfl` supplies `main()` +
  `yywrap()`, `-ly` supplies `main()` + `yyerror()`; link `-ly` before
  `-lfl` so a lex+yacc program without its own `main()` gets liby's
  (calls `yyparse`) rather than libfl's (calls only `yylex`).
- **Tier 16 is Solidity** (added in 0.42), for judge0 language id 3012.
  Foundry's `forge`, `cast` and `anvil` (release tarball, under
  `/usr/local/foundry-<version>/bin`) and a static `solc` (under
  `/usr/local/solc-<version>/bin`) are linked into `/usr/local/bin`. Each
  download is checked against a sha256 written in the Dockerfile, one per
  architecture, so a version bump needs both new values. forge-std and
  OpenZeppelin Contracts are source folders under
  `/usr/local/share/solidity-lib` (isolate mounts `/usr`, not `/opt` or
  `/var`), each with its licence files; each is cloned by tag and the RUN
  fails if the tag is not at the recorded commit. `ethers` is an `npm install -g`; judge0's helper loads
  it from the folder next to the `node` binary, because isolate does not
  pass `NODE_PATH` into the sandbox. `jq` is apt, `apt-mark manual`'d. The
  project settings (`foundry.toml`) and the scripts that run a submission
  live in judge0 (`db/languages/helpers/newton-solidity-*`), not here. The
  tier's last RUN builds and tests a contract that imports both libraries
  with `offline = true`. The tier adds 291 MB on amd64 and on arm64, of
  which Foundry is 251 MB (amd64) and 253 MB (arm64): `docker history` of
  a local build of Tier 7's Node lines plus this tier on `debian:bookworm`.

See `git log` for the 0.26 → 0.42 trim/revive chronology if you need to know
when a particular toolchain came or went.

## Repo layout you will care about

```
.
├── Dockerfile                          # upstream judge0/compilers:1.4.0 layout, frozen
├── NewtonDockerFiles/
│   ├── NewtonDockerfile-v1             # 0.25 production: layered on judge0/compilers:1.4.0
│   └── NewtonDockerfile-v2             # 0.26+ production: standalone on bookworm — USE THIS
├── bin/
│   ├── newton-test                     # 33-case smoke test (must pass before tagging)
│   ├── run-tests / debug-tests         # upstream tests, mostly unused
├── extra/                              # upstream "extra" flavour, ignored
├── slim/                               # upstream "slim" flavour, ignored
└── tests/<lang>/                       # upstream per-language tests; we don't run these
```

## What's in NewtonDockerfile-v2

- Base: `buildpack-deps:bookworm` (Debian 12). The pre-0.26 image was on
  `judge0/buildpack-deps:buster-2019-12-28` and required a sources.list
  rewrite to `archive.debian.org` to do anything.
- isolate v2 (sandbox) — cgroup v2 capable. judge0's `docker-entrypoint.sh`
  substitutes for `isolate-cg-keeper` (the systemd service that normally
  populates `/run/isolate/cgroup`), so the Rails app runs isolate in
  cgroup-v2 mode — RSS-based memory, `cpu.stat`-based time. Falls back
  silently to rlimit mode on cgroup-v1 hosts.
- One latest-stable per language family. **GCC pinned to 9.5.0 only**
  (modern GCC 14 path dropped in 0.28); ids 48/49/50/52/53/54 still serve
  the GCC 9.x ABI/diagnostic surface. ids 3003/3004 (GCC 14 C/C++) are
  archived on the judge0 side.
- Drops: Python 2.7, VB.Net. (Mono was dropped in 0.27 and re-added in
  0.30 for hiring-course C# coverage. 0.32 swapped the side-by-side SDKs
  from .NET 8 + .NET 10 to .NET 7 + .NET 8 — net7.0 is the hiring-course
  target. .NET 7 is out of Microsoft support since May 2024; pin is
  intentional and locked via `global.json` rollForward: disable.)
- Multi-arch (amd64 + arm64) via `ARG TARGETARCH` branching. arm64 falls
  back to bookworm `apt sbcl` and `apt fpc` (no upstream binaries) and
  uses LDC instead of DMD.

### Layer ordering rule

Tier 0 (foundation, frozen) at the top, the newest / most volatile tiers
at the bottom (currently Tier 16). Editing a tier invalidates its layer
and every tier below it, so the Python ML pip list (Tier 10) now also
rebuilds Tiers 11-16, and bumping a language version cascades to
everything below it.
**Append new languages at the bottom; don't insert in the middle.**

**Per-language ENV pins, not a mega-ENV.** Each language's version ENV
sits directly above its install RUN. Bumping one language invalidates
that ENV + RUN + everything below — never above. Don't consolidate pins
into a shared block at the top: a single bump there rebuilds the whole
image (45+ min lost to this on the JDK pin in 0.26 — don't recreate it).

## Build commands

```bash
# arm64 native (Mac dev) — ~2-2.5 hrs from scratch
docker buildx build --platform linux/arm64 \
  -f NewtonDockerFiles/NewtonDockerfile-v2 \
  -t newtonschool/judge0-newton-compiler:0.42-arm64 \
  --load .

# amd64 (EC2 / prod) — ~45-75 min on a c6i.4xlarge
docker buildx build --platform linux/amd64 \
  -f NewtonDockerFiles/NewtonDockerfile-v2 \
  -t newtonschool/judge0-newton-compiler:0.42 \
  --load .
```

Disk: needs ≥100 GB host volume; buildkit cache balloons to 30-50 GB
during a fresh build. **Run inside `tmux`/`screen`** on EC2 to survive SSH
drops.

## Smoke test

```bash
docker run --rm \
  -v "$PWD/bin:/work/bin:ro" \
  newtonschool/judge0-newton-compiler:0.42-arm64 \
  bash /work/bin/newton-test
```

0.42 has 33 cases: C# lanes, CircuitRun Arduino Uno and ESP32-S3 (blink
and Wi-Fi join), `man`, two flex/bison cases (lex-only with `-lfl`;
lex+yacc calculator with `-ly`), plus three Solidity cases (forge build and
test with both libraries; anvil with cast; ethers.js loaded without
`NODE_PATH`).
NASM and FreeBASIC are amd64-only upstream and SKIP on arm64. The
flex/bison cases have no presence guard on purpose — a missing `lex`,
`yacc`, libfl or liby is a FAIL, never a SKIP (see pitfall #12). The
Solidity cases have none either.

The target is every case PASS. The Uno case's inline `request.json`
mirrors judge0's `STDIN_CIRCUITRUN_ARDUINO` fixture (judge0
`bin/newton-smoke-test`); when the dist's request schema changes, update
both. The ESP32-S3 case's request mirrors judge0's `STDIN_CIRCUITRUN_ESP32_S3`
and runs id 3011's two commands: `judge0-compile` writes
`build/firmware.bin`, then `judge0-run` simulates it. It has no
presence guard of its own, so an image with the Uno and without the
ESP32-S3 FAILs. The Wi-Fi join case's sketch and request mirror judge0's
`SRC_CIRCUITRUN_ESP32_S3_WIFI` and `STDIN_CIRCUITRUN_ESP32_S3_WIFI`: it runs
the same two commands, the sketch joins the request's `wifi-ap` part, and
the case also fails if `judge0-run` leaves `artifacts/network.json` empty
or missing. All three check for `CIRCUITRUN_EVALUATE_ACCEPTED` via `t`'s
optional fourth argument (expected output; default `Hello, Newton!`).
Counts:

- native amd64 (prod): 33 / 0 / 0 expected. 0.39 (`f8f215e`) measured
  27 / 1 / 0 on the build box, the FAIL being CircuitRun's out-of-date
  `request.json`; that case now passes against the same image (below).
- amd64 emulated on an Apple Silicon Mac: 27 / 1 / 0, measured on the
  published 0.39 image (`e7ffeab5…`). The FAIL is `C# (Mono legacy)`
  aborting in Mono's x86 codegen (`offset == (gint32)offset`), seen only
  under emulation; Mono passes natively. 0.40, 0.41 and 0.42 not measured.
- arm64 native: 31 / 0 / 2 expected — not measured for 0.39, 0.40, 0.41 or
  0.42 (no arm64 image was built). 0.42's three Solidity cases PASS on
  local builds of Tier 7's Node lines plus Tier 16: arm64 native and amd64
  under emulation.

Don't tag/push if anything fails (except the Mono abort when emulating).

## Common pitfalls

1. **`/bin/sh` is dash, not bash.** RUN steps use POSIX shell. Bash-only
   constructs like `${var//pat/repl}` fail with `Bad substitution`. Use
   `tr` or compute the variant ahead of time as a separate `ENV` line.
2. **`cd <dir> && rm -rf <dir> && next-cmd` removes the cwd**, then the
   next command's open-cwd lookup fails ("rb_sysopen", "getcwd() failed").
   Always `cd /` (or `cd ..`) before `rm -rf`. Affects pip, Rscript,
   anything that opens cwd at startup.
3. **GCC 9.5.0, not 9.2.0.** GCC 9.2 was the upstream version but doesn't
   build cleanly against bookworm's modern glibc. 9.5.0 is the last 9.x
   patch and builds fine. Add `--disable-libsanitizer` to the configure
   for the same reason.
4. **GHC arm64 has no deb12 build.** Use `aarch64-deb11-linux` for arm64,
   `x86_64-deb12-linux` for amd64. The deb11 binary needs a libtinfo5
   shim because bookworm only ships libtinfo6.
5. **MARS jar URL uses major_minor only.** The release tag is `v.4.5.1`
   but the asset is `Mars4_5.jar` (no trailing `_1`). Don't try to compute
   the filename from the version string.
6. **Bash mirror at `ftpmirror.gnu.org/bash/` returns 403.** Use
   `ftp.gnu.org/gnu/bash/` directly.
7. **SBCL has no upstream arm64 Linux binary.** arm64 falls back to
   bookworm `apt sbcl` (2.2.x); amd64 keeps the SourceForge binary
   (2.4.10).
8. **DMD has no arm64 Linux binary.** arm64 uses LDC; amd64 uses DMD. The
   arm64 case adds a `linux/bin64/dmd` symlink so consumers can use a
   single path.
9. **nand2tetris-web-ide pins `node: "20.9.0"` exactly** in package.json.
   We're on Node 22 in 0.26+. Use `npm install --force` to bypass the
   engine pin.
10. **Adding to the top ENV block invalidates EVERYTHING below.** During
    initial 0.26 work, adding `JDK_FILE_VERSION` near the JDK pin caused
    a fresh GCC 14 rebuild (45+ min lost). For values needed only by one
    RUN, compute them inline in that RUN.
11. **man-db's config is `/etc/manpath.config`, not `/etc/man_db.conf`.**
    The latter doesn't exist on bookworm, and `sed -i` against a missing
    file exits **2**, failing the RUN. Also: bash's own `bash.1` `.TH`
    line reads `"GNU Bash 5.2"` with no patch level, so don't assert on
    `5.2.37` in rendered output — assert on `man -w bash` resolving into
    `/usr/local/bash-*` instead.
12. **Tier 11 purges flex, bison and autoconf (and automake with it).**
    Icarus Verilog's RUN installs `autoconf gperf flex bison` as build deps
    and `apt-get purge`s them, which also removes the copies Tier 0
    installed — and automake with them, since it depends on autoconf.
    So flex/bison silently vanished from every image
    from 0.29 to 0.38, and nothing noticed until the compiler-design lab
    needed them. autoconf/automake are still absent (no lane needs them
    today). Tier 15 owns flex/bison/m4/libfl/liby now: don't "fix" this by
    editing Tier 11 (cascading ~950 MB rebuild), and any new tier that
    needs flex/bison as build deps must not purge them — `apt-mark manual`
    does not stop an explicit `apt-get purge`. Assert presence in the tier
    that needs a tool, and make its smoke test FAIL rather than SKIP when
    the tool is missing. CI (`.github/workflows/build.yml`) only builds and
    pushes; it never runs `bin/newton-test`, so a later purge would ship
    green unless someone runs the smoke test by hand before repinning
    judge0.

## Image is published as

- Docker Hub: `newtonschool/judge0-newton-compiler`
- **CI tags by commit SHA, not semver.** `.github/workflows/build.yml`
  (manual `workflow_dispatch`, amd64 only) pushes
  `judge0-newton-compiler:<git-sha>` and `:latest`. The `0.3x` numbering
  below is a documentation convention carried in the Dockerfile's
  `org.opencontainers.image.version` label — it is not what CI pushes.
- Current label: **`0.42`** (Solidity: Foundry and solc). Earlier:
  0.25 → 0.41 in this repo's history (0.35/0.36 were skipped here: 0.37 was
  numbered above a `:0.36` tag judge0 once pinned, so the label never read
  as older than what was deployed).
- `Newton-School/judge0` pins this image by commit SHA in its
  `NewtonDockerfile` `FROM` line (e.g. `judge0-newton-compiler:f8f215e…`
  = label 0.39), so a label bump here changes nothing in prod until judge0
  repins to the new SHA. The 0.39 image was built by hand on the build box
  from this branch and pushed as `:f8f215eac832…` and `:0.39` (digest
  `sha256:e7ffeab5…`); prod's public judge0 stack runs on it.

## Production deploys

The compilers image is the **base image only** — judge0 builds on top.
Don't deploy this image directly anywhere; deploy `newtonschool/newton-judge0:<tag>`
from `Newton-School/judge0` instead.

## Working notes

- `docker-compose.dev.yml` doesn't live here; it lives in
  `Newton-School/judge0`. This repo is build-only.
- The upstream `judge0/compilers` repo is the original source; rebasing on
  it is generally NOT desired any more (Newton has diverged with the
  v2 single-Dockerfile rewrite). For curiosity, see
  https://github.com/judge0/compilers.
