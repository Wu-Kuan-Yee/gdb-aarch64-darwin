# gdb-aarch64-darwin

A native AArch64 Darwin backend for GNU GDB, packaged so that Apple Silicon
Macs can build a working debugger in one command.

Upstream GDB builds on macOS, but the binary it produces on an M-series Mac
cannot debug anything: the AArch64 Darwin native target does not exist, so
`target native` is undefined and `run` fails with

```text
Undefined target command: "native".
Don't know how to run.  Try "help target".
```

Homebrew's `gdb` has the same problem.  This project carries the missing
backend as a small patch series on top of upstream binutils-gdb, plus the
build and signing harness needed to make the result usable.  Builds track
the current upstream master by default; pass `--pinned` to build the
verified revision instead.

## What works

The smoke test in `tests/` exercises these on every build:

| Capability | Status |
| --- | --- |
| Mach-O ARM64 executables and symbols | works |
| Source breakpoints | works |
| `next`, `step`, `finish`, `continue` | works |
| Backtraces with symbols and line numbers | works |
| Register access (general purpose, `pc`, `sp`, NEON) | works |
| Hardware watchpoints (four ARM64 slots) | works |
| Thread listing and per-thread registers | works |
| Shared libraries, including `dlopen` and breakpoints inside them | works |
| Backtraces across signal handlers | works |
| `gdb -p PID` attach and detach | works; see [docs/SIGNING.md](docs/SIGNING.md) for hardened targets |
| C++ types, virtual dispatch, method arguments | works |
| Rust | struct/enum/tuple/slice printing plus `Vec`, `String`, `Rc`, `Arc`, `HashMap`, `HashSet`, `BTreeMap`/`BTreeSet` and common iterator/range/Chars pretty printers |
| Ada | verified with GNAT 16.2 arm64: breakpoints, records, arrays and backtraces |
| Objective-C | `[obj method]` evaluates through `objc_msgSend`; `po`/`pclass`; `print` automatically shows runtime class plus `-description` for object pointers (`set print objc-description off` disables it) |
| Python scripting | works when a Python with development headers is installed, or in the portable build; can also be linked statically with its runtime bundled (see docs/EMBEDDED.md) |
| C++ pretty printing | libc++ (`std::__1`) printers for string/string_view (all character widths), array, span, vector and vector<bool>, deque, list, forward_list, map/set and their multi variants, unordered containers, stack/queue/priority_queue, bitset, valarray, pair, tuple, optional, variant, unique/shared/weak_ptr, complex, chrono, initializer_list, atomic, filesystem::path and reference_wrapper are loaded automatically |
| Early `dlopen` | a helper reports the first image added by dyld, so pending breakpoints bind before a constructor calls into the library |
| Core files | `gcore` writes native Mach-O cores with `main bin spec` and `all image infos` notes; GDB reloads the executable, lists every user library in `info sharedlibrary` and reads it through its own `darwin-core` target |
| dSYM lookup | `<binary>.dSYM` is found by UUID and loaded automatically, so stripped user binaries keep source line information |
| Shared cache | `darwin-shared-cache` and `darwin-shared-symbol` parse the dyld shared cache, its subcaches and export tries; export names of every loaded cache image are loaded as minimal symbols by default, so `break printf`, `break CFRelease` and `break dispatch_async` resolve and `bt` names system-library frames |
| `info proc mappings` | works, including per-region file names |
| Catchpoints on system functions (`catch throw`, `catch syscall`) | limited: the system libraries live in the dyld shared cache and expose no symbols |
| `gdbstub` / remote debugging | not implemented by the upstream Darwin layer |

## Requirements

- Apple Silicon Mac (arm64), macOS 13 or newer
- Xcode or the Xcode command line tools
- Homebrew `gmp` and `mpfr`
- A code signing identity with a private key (an Apple Development
  certificate from a free Apple ID is enough)
- Optional: a Python with development headers (for example Homebrew
  `python`), which enables Python scripting in GDB.  The build detects it
  and configures `--without-python` cleanly when it is absent.

The build refuses to start without a signing identity, because a GDB that
is only ad hoc signed blocks in `taskgated` the moment it starts an inferior.
`./scripts/doctor.sh` checks all of the above and explains what is missing.

## Quick start

```sh
git clone <repository-url> gdb-aarch64-darwin
cd gdb-aarch64-darwin

./scripts/doctor.sh     # check the machine
./build.sh              # build, install, sign and test
eval "$(./scripts/env.sh)"
gdb --version
```

`./build.sh` installs into `./dist` by default.  The first run also clones
the upstream binutils-gdb repository into `.cache` (about 600 MB); later
runs reuse it.

To install somewhere else, for example next to other tools:

```sh
./build.sh --prefix "$HOME/Packages/gdb/aarch64-darwin"
```

### A self-contained build

By default the build links GMP and MPFR from Homebrew and enables Python when
a suitable interpreter is found.  For a binary that can be handed to another
Mac, build in portable mode:

```sh
./build.sh --portable
```

This stages static GMP and MPFR archives (from Homebrew, or built from the
pinned upstream sources when Homebrew is absent) and disables Python, so the
installed `gdb` links only against macOS system libraries.

### Full features without third-party libraries

```sh
./build.sh --embedded
```

Python and Guile are linked as static archives and their data directories
are installed under the prefix; `bin/gdb` is the debugger itself, not a
launcher, and GDB finds the runtimes through a compile-time root.

Add `--from-source` to build every dependency from its pinned tarball, so
not even Homebrew is needed at build time:

```sh
./build.sh --embedded --from-source
```

See [EMBEDDED.md](docs/EMBEDDED.md).  The build checks
this with `otool -L` and fails if a third-party library is still referenced.
The trade-off is no Python scripting in the portable binary.

## Using it

```sh
gdb ./a.out                 # debug a program built with -g
gdb --args ./a.out arg1     # pass arguments
gdb -p 1234                 # attach to a running process
```

Programs compiled normally with `cc -g` work without any extra steps: GDB
launches them itself, so the inferior does not need a special signature.
Only attaching to a process that is already running needs the target to be
signed with `get-task-allow`:

```sh
./scripts/sign.sh --target ./a.out
```

## How the build works

```text
patches/             the AArch64 Darwin backend and extensions, ordered diffs
scripts/bootstrap.sh clone upstream once, check out origin/master (or the
                     verified revision with --pinned), apply the patch series
build.sh             bootstrap, configure, make, install, sign, verify
scripts/sign.sh      apply the debugger entitlement with a real identity
scripts/verify.sh    debug tests/probe.c and check the result
```

The build is out of tree: sources stay in `.cache`, objects in `build/`,
the installed tree in `dist/`.  Nothing outside those directories is
modified.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for what the patches
change and why, [docs/BUILDING.md](docs/BUILDING.md) for the build options,
[docs/SIGNING.md](docs/SIGNING.md) for the macOS authorisation model, and
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) when something fails.

## Verifying an installation

```sh
./scripts/verify.sh
```

This compiles `tests/probe.c`, runs it under the installed GDB, and checks
that the breakpoint was hit, the backtrace is symbolic, `pc` and `sp` can be
read, the hardware watchpoint fired with the right old and new value, and
the inferior exited normally.  The build runs the same test automatically,
so a successful `./build.sh` already means the debugger works.

## Rebuilding and cleaning

```sh
./build.sh --reconfigure     # re-run configure
./build.sh --clean           # remove build/, keep the cached source
./build.sh --distclean       # remove build/, dist/ and .cache/
make verify                  # same as ./scripts/verify.sh
```

## Keeping the port current

By default every build fetches `origin/master`, applies the series with a
three-way merge and builds the result.  Ordinary drift, such as code moving
or a neighbouring comment being renamed, is absorbed automatically.  If
upstream changes the exact lines a patch modifies, the build stops, lists
the conflicting files and resets the cached tree, so a half-patched tree is
never compiled.

For a reproducible build (or when offline), use the revision in
`scripts/lib/common.sh` (`UPSTREAM_REV`):

```sh
./build.sh --pinned
```

`--pinned` trades currency for reproducibility: the patch files are left
alone.  When a latest build looks good, move the verified revision
deliberately as described in `patches/README.md`.  An explicit
`GAD_UPSTREAM_REV=<sha>` also implies `--pinned`, and `--offline` falls back
to the verified revision when `--pinned`/`--latest` was not given.

## Limitations

- The backend talks to the kernel through the Mach exception and thread
  APIs.  It does not use `ptrace`, so anything that needs single-stepping
  through the kernel, such as stepping over a `syscall` instruction, is
  not available.
- Hardware watchpoints are limited to the four ARM64 debug registers.
  GDB reports an error when a fifth is requested.
- The dyld shared cache has no local symbols on a release macOS, only
  export names and compact unwind tables.  GDB names system-library
  functions, sets breakpoints there through the hardware breakpoint
  registers, follows compact-unwind FRAME and FRAMELESS records, and loads
  the cache images' `__eh_frame` sections so DWARF-mode records can use
  GDB's CFI.  Line numbers are still unavailable, and a FRAMELESS
  frame is unwound by decoding its prologue from the function entry,
  tracking SP adjustments and where x30 is stored.  Compilers emit
  FRAMELESS only for leaves/tail calls (they use DWARF mode when the LR is
  saved), so in practice these frames have no saved LR and the backtrace
  stops; the analyzer covers hand-written assembly with compact-unwind
  directives.  Frame-mode user code keeps its DWARF unwinder.  `set
  darwin-unwind-stack-scan on` additionally enables a heuristic scan; it
  can invent frames, so it is off by default.
- Type-erased libc++ types (`std::function`, `std::any`) have no printable
  value; the printers cover every libc++ type whose state is reachable
  through its data members.
- Attaching to hardened processes owned by other users is refused by macOS
  regardless of entitlements.
- The port is a patch series, not an upstream submission; behaviour may
  change when upstream master or the verified revision changes.

## Licence

GPL-3.0-or-later, the same licence as GDB and binutils.  See [LICENSE](LICENSE).
