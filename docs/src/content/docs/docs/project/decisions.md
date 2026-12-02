---
title: Design Decisions
description: A summary of the zmake architecture decision records (ADRs) in the project wiki.
---

The project wiki in `.okfw/decisions/` holds the full ADRs. Each ADR records the
context, the decision, the consequences and the rejected options. This page
gives a summary of each.

### ADR-0001: Adopt an OKF wiki for project knowledge

An OKF wiki in `.okfw/` holds the architecture, the specs, the decisions and
the issues. The `okfw` CLI manages it. `PLAN.md` stays the phase checklist, and
each phase has a mirror issue in the wiki.

### ADR-0002: Zig 0.17.1, standard library only, Linux first

`build.zig.zon` pins Zig 0.17.1. zmake uses the Zig standard library only and
does not link libc. The jobserver calls `pipe2` and `fcntl` directly, so zmake
supports Linux first.

### ADR-0003: Adapt the NASA Power of 10 rules to Zig

The NASA/JPL rules for safety-critical code apply to zmake:

- No recursion. The evaluator and the graph use explicit stacks.
- Fixed loop bounds. A loop that reaches its limit returns an error.
- Functions of 60 lines or fewer, with two or more assertions each on average.
- One arena per run, capped by hard limits.

`scripts/nasa-lint.py` checks the rules that a script can check. Release
builds are `ReleaseSafe`, so the assertions stay active.

### ADR-0004: Modern mode declares tasks and infers phony targets

Modern mode adds `@name:` and `task name:`. It infers a phony target for a bare
name whose recipe does not refer to `$@`. The inference uses the name and the
recipe, not the state of the disk. A phony target that shadows a path runs and
prints a warning. Legacy mode does not change. See
[Tasks and Phony Inference](../../guides/tasks-and-phony-inference/).

### ADR-0005: Unsupported directives fail loudly

The parser rejects `include`, the conditionals, `define`, `export`, `override`
and `vpath` with `file:line`. The evaluator rejects functions outside its
four. A parser that does not know these lines misreads them, and the build
then does the wrong thing with no error.

### ADR-0006: Expansion uses an explicit frame stack

Make expansion nests, and Power of 10 forbids recursion. `Evaluator.expand`
keeps an explicit stack of at most 64 frames. Each frame expands one string. A
second frame for the same recursive variable gives the GNU error
`Recursive variable 'X' references itself (eventually)`.

### ADR-0007: Delete partial targets by mode

GNU Make deletes a partial file target after a failed recipe line only with
`.DELETE_ON_ERROR`. Legacy mode follows GNU Make. Modern mode deletes the
target by default, and keeps `.PRECIOUS` and `.SECONDARY` targets.

### ADR-0008: Take jobserver tokens through a private non-blocking descriptor

zmake opens `/proc/self/fd/R` again with `O_NONBLOCK`. It takes tokens from
that descriptor without blocking. The children keep the original blocking
descriptor. When no token is free, zmake waits for one of its own jobs. The
first job always runs on the implicit token, so zmake cannot deadlock. See
[Parallel Builds and the Jobserver](../../guides/parallel-builds/).

### ADR-0009: Document zmake with Astro Starlight on GitHub Pages

This site is an Astro Starlight site in `docs/`. GitHub Actions builds it with
bun and deploys it to GitHub Pages. The docs toolchain is not part of the Zig
build, so ADR-0002 does not change.

### ADR-0010: Keep a modern-mode ZMakefile next to the Makefile

The repo keeps a `Makefile` for GNU Make and a `ZMakefile` for zmake, with the
same targets. The `ZMakefile` uses `@name:` tasks and space-indented recipes.
The acceptance suite compares the dry runs of both files for each target. See
[Make Targets](../../reference/make-targets/).

### ADR-0011: Lazy functions use staged calls on the frame stack

`if`, `and`, `or` and `intcmp` expand only the arguments that they need.
`foreach`, `let` and `call` bind their variables in a scope and expand the body
in a child frame. The scope restores the shadowed variables after the body. No
function calls the evaluator again, so a recursive `$(call ...)` needs no
recursion in zmake. See [Functions](../../reference/functions/).

### ADR-0012: A reader evaluates each statement while it reads

The reader reads the input file line by line and applies each statement at
once, so a conditional sees the variables above it. Explicit stacks hold the
open conditionals and the open sources. `$(eval ...)` queues its text, and the
reader reads the text after the statement. An eval therefore takes effect one
statement later than in GNU Make, and a recipe cannot call `eval`. See
[Conditionals and define](../../guides/conditionals/).

### ADR-0013: Include files share the source stack and are not remade

`include` reads each file into a new source on the stack of ADR-0012. Each rule
keeps the name of its file for messages. A missing file stops zmake after it
reads all input, as in GNU Make. zmake does not remake an included file. When a
rule can make the file, zmake says so and stops. See
[Include Files](../../guides/include/).

### ADR-0014: Export flags decide the recipe environment

The evaluator keeps an export flag for each name and a switch for `export`
with no names. For each job, the executor starts from the environment of zmake,
adds each exported variable expanded for the target, and removes each
`unexport` name. Command-line variables and changed environment variables go
by default, as in GNU Make. See [Export and the Environment](../../guides/export/).

### ADR-0015: Directory search keeps the found path per node

A graph node keeps the path where `vpath` or `VPATH` found its file. The
automatic variables give the found paths. A target that is out of date gets its
own name back and rebuilds in the working directory, as in GNU Make. See
[Directory Search](../../guides/vpath/).

### ADR-0016: Target contexts are layers that a pre-pass builds

Each graph node gets the variable layers of the node that first needs it,
without the `private` variables, plus one layer of its own assignments. A pass
over the graph from the goals down builds the layers before the first job. The
evaluator reads the layers before the global variables. The same phase made a
serial build run in the depth-first order of GNU Make. See
[Target-Specific Variables](../../guides/target-variables/).

### ADR-0017: A double-colon target keeps one instance per rule

The graph node of a `::` target keeps each rule as an instance with its own
prerequisites and recipe. The executor decides each instance on its own and
runs the due ones in file order, in one job. Since this phase, zmake prints the
"is up to date" message of a goal when the goal is done, as GNU Make does.

### ADR-0018: Built-in rules come from GNU Make and follow the suffix list

A script generates the built-in variables and rules from `make -p` of GNU Make
4.3. The rules come after the rules of the input file and need their suffixes
in `.SUFFIXES`. The pattern search tries rules without a chain first. A rule
with the target `%` alone does not make a file of a specific type. See
[Pattern Rules](../../guides/pattern-rules/#built-in-rules).

### ADR-0019: Letter flags share one table for options and MAKEFLAGS

One table maps the letters `B`, `k`, `n`, `q`, `r`, `R`, `s` and `t` to their
flags, for the command line and for `MAKEFLAGS`. Under `-k`, a failed node fails
the nodes that need it, and the other nodes go on. Under `-q`, zmake runs
nothing and exits with 1 when a goal is out of date. Under `-t`, it sets the
time of each out-of-date file. See [CLI](../../reference/cli/).

### ADR-0020: A named fifo shares the jobserver off Linux

On Linux, a new jobserver stays a pipe. On macOS and the BSDs, it is a named
fifo, as in GNU Make 4.4. Each process can open a fifo with its own
non-blocking descriptor. `--jobserver-style` selects the style. A client off
Linux cannot share a pipe pool and uses `-j1`. `make cross` builds for macOS and
FreeBSD. See [Parallel Builds](../../guides/parallel-builds/#pipe-and-fifo).

### ADR-0021: CI runs every gate on Linux and the unit tests on macOS

A GitHub Actions workflow runs `make check` on Linux. On macOS (arm64 and
x86_64), it runs the unit tests and a smoke test of the fifo jobserver. The
acceptance suite compares bytes with GNU Make 4.3, which macOS does not have.
Each download of Zig and okfw has a pinned SHA-256 sum.

### ADR-0022: A static pattern rule gives one explicit rule per target

At read time, `objs: %.o: %.c` becomes one explicit rule for each target. The
stem replaces `%` in each prerequisite, and `$*` gives the stem. A target that
the pattern does not match gives the GNU Make warning. `$|` gives the
order-only prerequisites. See
[Pattern Rules](../../guides/pattern-rules/#static-pattern-rules).

### ADR-0023: The acceptance suite runs on macOS against GNU Make 4.3

The macOS CI jobs build GNU Make 4.3 from source and run the acceptance suite.
The script uses only portable commands. The first run found a bug: the macOS
file system ignores case, so zmake read `Makefile` as `makefile` and found
`util.C` for `util.c`. On macOS, zmake now checks the exact case through a
directory listing, as GNU Make does.

### ADR-0024: CI runs the tests in a FreeBSD VM

GitHub has no FreeBSD runner. A CI job boots a FreeBSD 15.1 VM with the
`vmactions/freebsd-vm` action, pinned to a commit. The VM gets Zig 0.17.1 and
GNU Make 4.3 with pinned SHA-256 sums, and runs the unit tests and the
acceptance suite.

### ADR-0025: The version line names the git commit of the build

`zmake -v` and `zmake --version` print `zmake VERSION (COMMIT)` and exit 0.
VERSION comes from `build.zig.zon`. COMMIT is the full git commit at build
time, with `-dirty` for a change to a tracked file, or `unknown` without git.
A script can compare the commit with a pinned value. See
[CLI](../../reference/cli/#version-line).

### ADR-0026: semscope checks the Power of 10 rules

`make lint` runs semscope with the `nasa-p10` ruleset on `src/`. semscope
checks all ten rules. Without semscope on the `PATH`, the task runs
`scripts/nasa-lint.py`, which checks six rules. CI uses this path until it can
install semscope.

### ADR-0027: Man pages are mdoc files installed under the prefix

The man pages `zmake(1)` and `zmakefile(5)` are mdoc files in `man/`. No tool
generates them. `zig build` installs them in `share/man` under the prefix of
the binary. The recommended prefix is `~/.local`. `man` on Linux, macOS and
FreeBSD then finds the pages through `PATH`, with no `MANPATH` change.

### ADR-0028: A tag push builds the release archives on Linux

A push of a tag `vX.Y.Z` runs `.github/workflows/release.yml`. The workflow
runs every CI gate on the tagged commit. Then `make dist` cross-builds three
archives on Linux: `linux-amd64` and `linux-arm64` (static binaries) and
`macos-arm64` (an ad-hoc signature). A native runner unpacks and runs each
archive. The last job makes a build-provenance attestation and a draft
release with `SHA256SUMS`. A person publishes the draft. The macOS binary has
no Developer ID signature and no notarization. A later release can add them.

### ADR-0029: zmake runs on Windows x86_64 with sh.exe and a semaphore jobserver

zmake builds for Windows on x86_64. Each recipe line runs in `sh.exe -c`.
Windows finds `sh.exe` through `PATH`, for example the one of Git for Windows
or MSYS2. As in GNU Make for Windows, `\` also separates the parts of a name, and
`C:/` starts an absolute name. `;` separates the directories of `VPATH`.
The parser skips the `:` of a drive name. zmake gives the shell names with
`/`. A new jobserver pool is a named semaphore `gmake_semaphore_PID`, and
`--jobserver-style=sem` selects it. NTFS ignores case, so the exact-case check
also runs on Windows. `make dist` adds a `windows-amd64` zip archive. CI runs
the unit tests and a smoke test on Windows. The acceptance suite does not run
there yet.

### ADR-0030: CI downloads Zig from the community mirrors first

`scripts/fetch-zig.sh` downloads Zig for each CI job and for the release. It
tries the Zig community mirrors in a random order, then ziglang.org. curl
stops a slow source, and the script tries the next one. The script checks the
pinned SHA-256 of each file, so a mirror cannot change the archive. A
ziglang.org outage does not stop CI or a release.

### ADR-0031: CI downloads GNU Make through ftpmirror.gnu.org with a mirror fallback

The macOS jobs and the FreeBSD VM build GNU Make 4.3 from source.
`scripts/fetch-gnu-make.sh` downloads the source archive from
`ftpmirror.gnu.org`, then from `ftp.gnu.org`, then from five large GNU
mirrors. `scripts/fetch.sh` tries each source and checks the pinned SHA-256,
as for Zig. The first pass drops a source that sends less than 1 MB/s
for 20 s. A second, slower pass runs only if no source is that fast. An
outage of ftp.gnu.org does not stop CI.

### ADR-0032: whac scans the work tree and the git history for secret leaks

`make leaks` runs `whac scan .` and `whac scan --git .`. The second command
reads each commit of the history. `make check` runs the gate, and CI installs
a pinned `whac` release for it. A false positive goes into
`.whac/allowlist.cue` with its fingerprint and a reason. Rotate a real secret
and remove it from the history. Do not allowlist it.

### ADR-0033: $(sort) and $(wildcard) sort by byte value, not by locale

`$(sort)` and `$(wildcard)` compare words as unsigned bytes. The order is the
same on each host and with each locale. GNU Make sorts the matches of
`$(wildcard)` by the locale, and it compares the first byte of a word in
`$(sort)` as a C `char`. zmake does not copy these two behaviors. For ASCII
words in the `C` locale, the two tools give the same order.
