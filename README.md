# Lateralus `stdlib/time/tz` tutorial — working demo

A finished tutorial for the `stdlib/time/tz.ltl` module proposed in
bad-antics/lateralus-lang#2880, built and verified against the current
checkout (`6005e44`). This repo is the public demo layer: the verified results,
the checks that were run, and the delivery terms. The full tutorial text and
its runnable examples are delivered as a PR to the upstream repo on
confirmation (see *Delivery* below).

## The headline case runs — Europe/Berlin DST, verified two ways

The tutorial's central exercise resolves the autumn overlap and the spring
gap for Europe/Berlin. Every output below was produced by running the
example on this checkout and independently cross-checked against the system
TZif data and Python `zoneinfo` (full logs in
[BERLIN-RESULTS.txt](BERLIN-RESULTS.txt)):

```text
2026-10-25 02:30 occurs twice:
  epoch 1792888200  utc_offset 7200  CEST   (first occurrence)
  epoch 1792891800  utc_offset 3600  CET    (second occurrence, one hour later)
2026-03-29 02:30 does not exist:  candidates []
Transition boundaries verified to the second for both 2026 changes.
Negative control: a transition table shifted by one second is rejected (exit 1).
```

## One finding you should know about

While building this, we verified — with recorded probes, re-run independently
— that the module as checked in cannot currently be executed by the repo's
own toolchain: `bin/ltlc` (3.2.0) fails on the `::` import at the top of
`tz.ltl`, the unmodified `at()` / `utc_offset()` / `from_wall()` bodies fail
isolated parse checks, and the TZif reader behind `load()` is a stub that
constructs an empty transition table (tz.ltl, lines ~132–139). So no tutorial
example can run against the module as-is today.

The tutorial handles this honestly, in three clearly separated parts:
(a) the module's API and semantics as designed, documented from source;
(b) a runnable adaptation of the Berlin exercise that implements the same
semantics and produces the verified outputs above; (c) the upstream
limitations, stated plainly. Nothing in (b) is presented as the original
module running.

## What the full tutorial covers

`load`, `Tz` / `Transition` / `Rule`, `at`, `now_in`, `ZonedDateTime`
(`utc_offset`, `abbreviation`, `to_iso8601`, `shift`, `in_zone`),
`from_wall` with `AmbiguityPolicy`, the `TzError` cases (`Ambiguous`,
`Missing`, `NotFound`, `Malformed`), the Berlin autumn-overlap and
spring-gap cases end to end, and a one-command runner that executes every
example.

## Delivery — structured to protect the buyer

The tutorial is complete and verified. Rather than posting the full text
publicly before anything is agreed, delivery works like this:

1. You review this demo layer first — results, checks, coverage.
2. On your confirmation, the complete tutorial + examples land as a PR in
   bad-antics/lateralus-lang, ready to run as-is.
3. Payment is released only after you have run it and accepted the PR — the
   money stays on your side until the work checks out; we don't take payment
   up front either.

Core-file fingerprints (SHA-256, recorded at build time so the delivered PR
can be matched against exactly what was demonstrated):

```text
94b8d98f82c8038e63292bfc07819a21ee86493d6abdb46524644304d524a6b6  tz-tutorial.md
a48ed63b92d207269dff5b8c88c97184fa550d9191ae59c683543474d8f7aed8  examples/berlin.ltl
```
