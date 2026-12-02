---
title: Contributing
description: The zmake development loop, the Power of 10 rules, the writing style and the project wiki.
---

## Requirements

- Zig 0.17.1
- GNU Make, for the acceptance comparison
- Python 3, for the lint scripts
- mandoc or groff, for the man page lint
- `okfw`, for the project wiki
- `whac` 0.2.0, for the secret scan (`make leaks`)
- bun 1.3.9, for this site only

## The development loop

zmake works one phase at a time. `PLAN.md` holds the phases.

1. Read `PLAN.md`. Take the first unchecked phase and its wiki issue.
2. Implement only that phase. Use the Zig standard library only.
3. Run `make lint test`. Run `make acceptance` when the change touches the executor.
4. Fix each failure and run all gates again. Do not weaken or delete tests.
5. Record each decision as an ADR. File each bug as an issue in the wiki.
6. Update the pages of this site for the delivered features. Run `make docs-build`.
7. Run `make check`. All gates must pass.
8. Commit the code, the wiki and the docs together. Make one commit per phase.

See [Make Targets](../../reference/make-targets/) for each gate.

CI runs `make check` on Linux for each push and pull request. On macOS (arm64
and x86_64), it runs the unit tests, the acceptance suite and a smoke test of
the fifo jobserver. CI builds GNU Make 4.3 from source on macOS, because the
suite compares bytes with it. A FreeBSD VM runs the unit tests and the
acceptance suite. `tests/acceptance.sh` uses only commands that work on Linux,
macOS and FreeBSD.

## Power of 10

The code follows the NASA/JPL Power of 10 rules, adapted to Zig
([ADR-0003](../decisions/#adr-0003-adapt-the-nasa-power-of-10-rules-to-zig)):

- Do not use recursion. Use an explicit stack with a fixed limit.
- Give each loop a bound. A loop that reaches its bound returns an error.
- Keep each function at 60 lines or fewer.
- Write two or more `assert` calls per function on average.
- Do not add function pointers, vtables or factories.

`make lint` runs semscope with the `nasa-p10` ruleset. Without semscope on
the `PATH`, it runs `scripts/nasa-lint.py`. A suppression needs a reason:
`// semscope: allow(NASA-P10-04) <reason>` or `// nasa-lint: allow(R4) <reason>`.

## Writing style

All documentation follows ASD-STE100 Simplified Technical English. This
includes this site, the wiki, `README.md` and `PLAN.md`.

- Use active voice and the simple present tense.
- Keep a descriptive sentence at 25 words or fewer, and a procedural step at 20 or fewer.
- Do not use words such as `should`, `will`, `just` or `simply`.

`make docs-style` runs `scripts/ste-check.py` on every page. It also checks
the text of the man pages in `man/`.

## Man pages

`man/zmake.1` and `man/zmakefile.5` use the mdoc macros
([ADR-0027](../decisions/#adr-0027-man-pages-are-mdoc-files-installed-under-the-prefix)).
Update them in the same commit as the change:

- A new or changed option of the command line changes `man/zmake.1`. Acceptance scenario 23 fails when `zmake --help` shows an option that `man/zmake.1` does not have.
- A change to the modern-mode syntax changes `man/zmakefile.5`.

`make lint` checks the macros. To read a page before you install it, run
`man ./man/zmake.1`.

## Release a version

A push of a tag `vX.Y.Z` makes a draft release
([ADR-0028](../decisions/#adr-0028-a-tag-push-builds-the-release-archives-on-linux)).

1. Set the version in `build.zig.zon`.
2. Add a `## X.Y.Z` section to `CHANGELOG.md`. The release notes come from this section.
3. Run `make check`. Merge the change to `main`.
4. Run `make dist` on a clean work tree. Look at the archives in `zig-out/dist`.
5. Tag the merge commit on `main`: `git tag -a vX.Y.Z -m "zmake X.Y.Z"`.
6. Push the tag: `git push origin vX.Y.Z`.
7. Read the draft release on GitHub. Publish it.

The workflow runs every CI gate on the tagged commit. Then it builds the
archives on Linux and runs each archive on a native runner. A tag with a
`-`, for example `v0.2.0-rc.1`, makes a draft pre-release. The part before the
`-` must be the version in `build.zig.zon`.

## The project wiki

The OKF wiki in `.okfw/` holds the architecture, the specs, the decisions and
the issues. Search it before you change a design: `okfw search "<query>"`.
Use `okfw move` and `okfw delete`, not `mv` and `rm`, so the links stay valid.
