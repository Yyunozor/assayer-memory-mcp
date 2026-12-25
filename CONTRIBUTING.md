# Contributing

This repository publishes a page and its evidence: the prose, the screenshots
and [`claims.json`](claims.json). The register holds one entry per claim.
Entries with a check are replayed against live data at every publish. The
others are historical records or third-party figures, kept as they were read,
and no check replays them. Some figures in [`docs/`](docs/) have no entry at
all. The engines are not in this repository yet, so there is nothing to build
or compile.

**The most useful issues are about the measurements.** The shapes that help:

- a figure that does not survive its own stated bound, or a bound so loose it
  could never fail;
- a statistical reading done wrong: [`docs/retrieval.md`](docs/retrieval.md)
  measures the retrieval work here against plain `grep`, and a stronger case
  against that work is welcome;
- an arm the benchmark should have run before it drew its conclusion.

Name the figure, say how it should have been measured, and say what result
would settle it. One limit applies to every report: **the corpus is the
maintainer's private notes and cannot be published**, so no one outside can
re-run a measurement on it. The most useful report names a public corpus that
would settle the question.

Patches to the pages are welcome, for example to fix a dead link, a wrong
number or a proof that reads backwards.

**One thing to know before you send one.** This page is published as a single
commit, force-pushed, so this repository keeps no history of its changes. A
merged change is committed again under the repository's own author. Your name
stays in the issue and its thread, and does not appear in the git history.
This is deliberate. If it does not suit you, say so in the issue; an issue
with no patch is also welcome.
