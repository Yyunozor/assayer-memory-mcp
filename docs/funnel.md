← [assayer](../README.md) · [the reading surface](brief.md) · [retrieval,
measured](retrieval.md) · [details](details.md)

# The verdict funnel

Until ingestion was paused on 2026-09-09, new notes reached the queue faster
than the maintainer gave verdicts, so without a way to drain it the queue could
only grow. The verdict funnel was built to drain it. It has three stages, each
with its own cost and its own authority. Only the last stage may write.

On 2026-12-25 a one-off sort, approved by the maintainer, changed the status of
notes in bulk, outside this funnel ([details](details.md#the-corpus)). The queue holds 30 notes since then: 29 are mature
and one is a spark (read 2026-12-25). The local page lists them under *To
read*, where a person can open a note and give its verdict.

The problem, measured on 2026-08-07: 258 items in the queue, 240 of them inbox
notes, with a median age of 8 days. The maintainer had given one verdict in two
days. Emptying the queue by hand meant 258 readings.

---

## Stage 1: triage, free

This stage calls no model, so it costs nothing. It uses no network and does
not write into the vault.
It splits the queue and derives signals. It gives no verdict.

**The maturation threshold is 5 days** (read in the code on 2026-12-04). On
2026-08-07 the synthesis pass grouped 2 to 5 similar notes into a trend note
and archived the sources it absorbed. It ran on every ingestion cycle, four
times a day, so by the age of five days a note had had about twenty chances to
be absorbed and leave the inbox on its own. A note still in the inbox after
five days counts as a **durable singleton**: the synthesis pass had not
clustered it, and only a verdict moves it. Ingestion has been paused since
2026-09-09.

On the real queue that day, 78 notes were aged 0 to 4 days and 162 were aged 5
or more. Triage held the younger group, about a third of the inbox notes, out
of the recommendation stage, and nobody had to read them to do it. A maturing
note stays in the queue and comes back on the next run.

**Notes tagged `etincelle` (French for *spark*) go to their own partition**,
whatever their age. A spark is kept on purpose until something connects to it,
so its age is no reason to rule on it. Stage 2 reads only the mature partition,
so sparks never reach the model, and no prompt has to mention them.

## Stage 2: recommendation, batched

This stage reads the mature partition, writes one file and calls a model. It
does not call the write path or touch the vault, so no note's status changes.
Two guards enforce this. Every write goes through a guard that refuses
any path inside the vault. Every subprocess goes through a guard that refuses
any command line that names the write path or `--apply`. Both are tested by
mutation: breaking a guard must turn a test red.

Three bounds limit the cost. Values read in the code on 2026-12-04:

| Bound | Value | What it stops |
|---|---|---|
| Batch size | 12 notes per call | the model sees title, claims and signals, without the body, so the price of a batch stays predictable |
| Cache | keyed on a byte hash of the note | a note already recommended and unchanged is not paid twice while its cache entry is kept; a re-run on an unchanged queue makes no call |
| Ceiling | a fixed spend per run, checked before each call | when reached, the run stops cleanly with exit 0, and the remaining notes wait for the next run |

Because it does not see the body, the model must give low confidence when
title and claims are not enough to decide.

A circuit breaker handles failures that are not about cost. Three call
failures in a row (read 2026-12-04), or an error that means an expired session or quota, stop
the run. A failed batch keeps its notes eligible, and they are retried on the
next run with the cache intact.

## Stage 3: ratification, human

A verdict is written to the vault only when a person gives it, on the local
page or by running a command, and no scheduled job gives one. The rest of this
section describes the command that ratifies a batch. The page can ratify a batch
too, after a screen that shows its impact, and it goes through the same code.

Dry-run is the default. Without `--apply` the command lists and stops: it opens
no file for writing, takes no vault lock, and does not call the write path.
The test checks that the write path is never called. Checking the vault
afterwards would not be enough, because a failed write also leaves it
unchanged.

**It runs in no pipeline, scheduled job, git hook or cron.** A repo-wide test
sweeps the scheduled jobs, shell scripts, hooks and Python modules, and fails
if any of them names this command. If someone wires it into ingestion, the
suite turns red before the vault changes.

Five hard rules:

- **`--apply` accepts only `haute` (high) confidence** unless a second flag is
  given. No flag lets low confidence through: a low recommendation means the
  model did not know, and applying a batch of them would ratify guesses.
- **A note whose hash changed since its recommendation is skipped**, by name.
  The hash is checked twice, at selection and just before the write, because
  a large batch takes seconds and ingestion writes to the same vault.
- **The batch stops at the first write error.** What was applied before the
  error is named on screen and in the journal, and the exit code is 1.
- **Each `--apply` run writes one summary line** to the existing journal. The
  item lines come from the writes themselves, and the summary line records
  zero writes of its own.
- **A batch that touches a note with 3 or more inbound links refuses
  `--apply`** without an explicit flag (threshold read 2026-12-04). This rule
  protects notes that other notes depend on. An item whose impact is unknown
  needs the same flag, so the guard fails closed.

The dry-run shows each item's inbound links: the count and the themes they
come from. Three inbound links on a trend note, all from one theme, are the
usual pattern: the notes it summarises cite it. Three links from three
different themes mark a crossroads of the corpus. The count alone does not
tell the two cases apart, so the flag asks a person to read the list.

The vault lock is taken once for the whole series, so ingestion cannot write
in the middle of a ratification.

---

## What it has done

On 2026-08-10, two commands ratified **122 recommendations**: 98 kept, 24
archived and **0 skipped**, each written item by item through the journalled
path. The queue went from 273 to 151 that day. The 223 recommendations behind
them took four runs, each note paid once.

This run is kept in the claims register as a dated record. No check replays it.

## What it does not do

- **No batch defer.** Pushing a hundred items back by a week would settle
  nothing, so the recommendation filter accepts only the two final values.
- **No invented recommendation.** An item without a fresh recommendation never
  enters a batch, whatever the filter says.
- **No fallback on a path stem.** The queue id reaches the write path intact,
  and the write path keeps its containment guard.
