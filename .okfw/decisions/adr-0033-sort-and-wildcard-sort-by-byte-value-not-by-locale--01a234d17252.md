---
x-okfw-id: "01a234d1-7252-79f0-b9d7-4050125909c7"
title: "ADR-0033: $(sort) and $(wildcard) sort by byte value, not by locale"
type: "ADR"
tags:
  - "adr"
  - "functions"
  - "compatibility"
x-okfw-created: "2026-12-01T21:34:31-06:00"
x-okfw-timestamp: "2026-12-01T21:34:31-06:00"
description: "zmake sorts the words of $(sort) and $(wildcard) as unsigned bytes, so the order does not change with the locale or the platform, unlike GNU Make."
---

# ADR-0033: $(sort) and $(wildcard) sort by byte value, not by locale

**Status:** Accepted
**Date:** 2026-12-01
**Source:** The request of the user. A test of GNU Make 4.3 on Linux x86_64 on 2026-12-01.

## Context
`$(sort)` and `$(wildcard)` give their words in a sorted order. A sorted list often sets a link order or the order of the members of an archive.

GNU Make 4.3 does not sort these words in one way:

- `$(wildcard)` sorts the matches as the C library `glob` sorts them. That order follows the locale. With `LC_ALL=en_US.UTF-8`, the matches of `*` are `a A b B é Makefile _x z.c Z.c`. With `LC_ALL=C`, they are `A B Makefile Z.c _x a b z.c é`.
- `$(sort)` does not use the locale. It compares the first byte as a C `char` and the remaining bytes as unsigned bytes. On x86_64, `char` has a sign, so a word that starts with a byte of 0x80 or more sorts before all other words. `$(sort b B a A _x é z Z)` gives `é A B Z _x a b z`. Where `char` has no sign, for example on Linux arm64, the same word sorts last.

## Decision
- `$(sort)` and `$(wildcard)` compare words as unsigned bytes (`std.mem.order(u8, ...)`). The locale has no effect.
- `$(sort)` removes duplicate words. `$(wildcard)` sorts the matches of each pattern and keeps the order of the patterns, as GNU Make does.
- zmake does not copy the locale order or the signed `char` comparison of GNU Make. The Compatibility page of the documentation lists these two differences.

## Consequences
- A makefile gives the same order on each host and with each locale.
- For ASCII words, `$(sort)` gives the same order as GNU Make.
- `$(wildcard)` gives the same order as GNU Make when the locale is `C` or `C.UTF-8`.
- A word that starts with a byte of 0x80 or more sorts last in `$(sort)`. On x86_64, GNU Make sorts it first.
- zmake does not need locale data. The binary stays static and uses only the standard library ([ADR-0002](/decisions/adr-0002-zig-0-17-1-standard-library-only-linux-first--01a1d30ae676.md)).

## Alternatives considered
- **Sort by the locale, as `glob` does.** Rejected: the order of a build then changes with `LANG`, and zmake needs locale data on each platform.
- **Copy the signed `char` comparison of GNU Make.** Rejected: its result changes with the platform, and it does not agree with the order of the remaining bytes.
- **An option to select the order.** Rejected: no user asked for it, and it adds a second behavior to test.
