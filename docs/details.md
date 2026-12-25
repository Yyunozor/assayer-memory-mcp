← [assayer](../README.md) · [retrieval, measured](retrieval.md) · [the verdict
funnel](funnel.md) · [the reading surface](brief.md)

# Details

The parts the front page leaves out: the engines, the guards, the corpus
figures and what is not running. A figure whose entry in
[`claims.json`](../claims.json) has a check is replayed at each publish. Every
other figure on this page carries the date it was read.

## The engines

For each engine, the table gives what starts it and what reads its output.

| Engine | What it does | Started by | Read by |
|---|---|---|---|
| **Local page** | a Python step reads the news and market databases, then one Rust program builds the local page and serves it; an older Python version takes over if it fails | every hour, or a button on the page | the maintainer |
| **Idea loop** | a written procedure, dated 2026-12-24, that no code enforces: ideas from notes, a trial with its bar set first, a verdict | the maintainer | the ideas view |
| **Vault server** | read-only MCP tools, four of them on 2026-12-25 | an agent request | agents |
| **Retriever** | BM25 over the whole note, with no vector database to run; a second mode that fuses BM25 and dense vectors (RRF) is out of service, see below | every search | agents |
| **Index refresh** | rebuilds the dense index when more than 10 notes are newer than it (threshold read 2026-12-25); silent when idle | end of ingestion | the retriever |
| **Cross-theme probe** | pairs candidate notes across themes by arithmetic, with no model and no cost | a manual run; its scheduler ships unarmed | its report |
| **Articulator** | writes why two paired notes connect, or refuses | each candidate pair | the human verdict |
| **Bridge writer** | the only writer into the bridge layer | a manual run | the corpus |
| **Directed evaluation** | scores each new note against workstreams and open questions | every ingestion | the verdict funnel |
| **Verdict funnel** | free triage, cached batch recommendations, bulk human ratification | a manual run | the human queue |
| **Health loop** | runs 7 model-free health probes, none of which calls a model; one JSON state file | every day | the dashboard, and a notification on change |
| **Claims guard** | replays each claim that has a check against live evidence | every day and every publish | the front page |
| **Tracker** | derives pipeline and subject state from sources that already exist | end of ingestion; every hour with the page | *where does X stand* |

The dense index holds 2,123 notes (2026-12-25). It was last built on
2026-09-05, from 384-dimension vectors computed by a local model (read
2026-12-04). Search uses it only when a caller asks for the fused mode.

The fused mode is out of service (read 2026-12-25): 1,156 files of the vault,
translations included, are newer than its index, the limit is 20, and a request for it falls back to the lexical
mode.

## The page, from Python to Rust

The page used to be built by Python code. The Rust program that replaced it on
2026-12-24 was held to the same output, down to the byte.

On 2026-12-25 both built the page from the same copy of the vault, with the
clock frozen at two dates, 2026-08-11 and 2026-12-25. The two pages were equal
byte for byte each time, over 15 million bytes. The news and market databases
were left out of that copy, so their panels are outside this comparison.

The server that delivers the page is part of the same program. It
still calls Python code for the queue and the verdicts. It refuses some
malformed requests that the Python server accepted.

## Speed

Measured on 2026-09-27: a new process answers its first search in ~0.9 s on a
3,300-note vault once the parsed vault is cached on disk (median of 9 quiet
runs). The first process after a vault write parses every note again and takes about 3 s.

Search changed on 2026-12-25, when it began to leave archived notes out. Replayed
that day on a busy machine, one pass gave 1.04 s and 3.3 s, each the median of 3
runs, within the bounds of the check. Another gave 4.0 s for the second figure,
outside them, and the last was inconclusive. Load only slows a run. Both figures
have yet to be measured again on a quiet machine.

## The guards

The guards are code with tests. The private source tree, which holds assayer
and other tools, has 2,715 tests collected in four test roots (2026-12-25).

| Guard | What it does |
|---|---|
| Destructive-command hook | blocks `rm -rf` outside one allowed path, and SQL `DROP`, `TRUNCATE` or `DELETE` with no `WHERE` |
| Model hook | blocks any agent spawn that does not name a model from a fixed allowlist |
| `pre-commit` | blocks protocol drift, compared by normalized identity |
| `pre-push` | runs three of the four test roots before each push, and the fourth, the slowest, only when a file changed since the remote main branch has a path containing `scripts/tests`, `scripts/oss_pr_gate` or `scripts/lint_`; it refuses the push when a test fails, and `git push --no-verify` skips it (read 2026-12-25) |
| Schema hook | audits vault writes after the fact and appends each violation to a log |

Where a backlog is too large to fix at once, the dead-reference guard works as
a ratchet: the count may not rise, and the ceiling lowers itself when repairs
land.

Some checks have only a floor. The test-count check fails when the measured
count falls below the published one, and it passes when the count grows.

The health loop had twelve probes until 2026-12-25. Five were removed: two
watched machines that are stopped, one watched an index that search no longer
uses by default, and two compared dates or numbers copied by hand into
documents. None of their alerts called for an action. The report had been red on
every run since 2026-08-06, so a new failure did not stand out. Each probe that
remains names the failure and what to do about it. On 2026-12-25 the report was
still red, on two of the seven probes.

## The corpus

| | Value | Measured |
|---|---:|---|
| Markdown files under version control, templates excluded | 3,297 | 2026-12-25 |
| Canonical notes / translations among them | 2,152 / 1,138 | 2026-12-25 |
| Notes that search reads by default / archived notes | 212 / 1,928 | 2026-12-25 |
| Share of notes with malformed front matter | 0 % | 2026-12-25 |
| Cross-theme links between canonical notes | 491 | 2026-12-25 |

The files that are neither canonical nor translations carry no front matter.
Search and archives leave the index notes out of their two counts. On
2026-07-28 a repair pass took malformed front matter from 9 % of the notes to
0 %; the replayed check fails above 0.5 %.

Part of the vault was archived before 2026-12-25. That day a sort went through
the notes again: it archived 773 of them and brought 77 back. A note stayed when
a precise sentence in it still serves a project, or when it carries an idea. The
sort changed 1,118 files, translations included, and deleted none. An archived
note keeps its file, and a direct link still opens it.

Each note holds one idea. A translation is a separate file: it carries a hash
of its source, regenerates when the source changes, and stays out of the
graph and the link counts. The vectors, the lexical index, the thematic graph
and the rendered page are all derived from the notes and can be deleted, then
rebuilt from them.

## What is not running

- **The model-calling ingestion has been paused since 2026-09-09.** It was a
  cost decision: in the months before, it wrote far more notes than anyone went
  on to use. The engines started at the end of ingestion are idle until it
  comes back.
- **Agents hardly use the server.** Its own log, from 2026-09-04 to 2026-12-24,
  holds 4 calls that look like real work, all on 2026-09-27. The log does not
  record the caller; the other lines look like checks and tests.
- **The paid stage of the bridge chain is manual.** It stays manual while the
  human verdict queue is the bottleneck, because a scheduled billed stage would
  only grow that queue.
- **The bridge chain's scheduler ships unarmed.** Arming it installs a daemon
  that keeps running on the machine, so that step is left to the maintainer.
