← [assayer](../README.md) · [the verdict funnel](funnel.md) · [the reading
surface](brief.md) · [details](details.md)

# Retrieval

This page holds two benches. The first, measured 2026-12-03, is the one behind
the current default. The second, frozen 2026-07-29, is kept as the record of
the earlier retrieval path; its numbers change only by re-freezing it with a
new date.

---

## The whole-note bench, 2026-12-03

Since 2026-09-27 the vault server answers with BM25 over the whole note by
default: title, claims, lead paragraph and body, weighted 3, 2, 1 and 1. The
vault server and the retrieval engine share these weights and the same BM25
constants. The hybrid path is out of service (read
2026-12-25): 1,156 files of the vault,
translations included, are newer than its index, the limit is 20, and a request
for it falls back to the lexical mode.

Since 2026-12-25 search leaves archived notes out unless the caller asks for
them. The bench searches all of its 229 notes, so it does not measure that
filter.

Measured 2026-12-03 on the retrieval engine: 123 questions, each with a known
answer note, over 229 notes (the 241 notes of the earlier bench, less its 12
index notes), with no model and no network. Every figure matches the runs of
2026-09-27.

| | Lexical, fields only | BM25, no body | Whole note, the default | Whole-body `grep` |
|---|---:|---:|---:|---:|
| hit@4 | 0.650 | 0.691 | **0.894** | 0.854 |
| hit@10 | 0.707 | 0.789 | **0.951** | 0.911 |
| MRR@10 | 0.555 | 0.606 | **0.815** | 0.748 |

The first column is the engine's `lexical` mode: title, claims and lead
paragraph, with no body and no dense vectors. Before 2026-09-27 the vault
server served `auto`, which ran this lexical search first and kept a dense
search behind it for coverage. This bench does not measure that dense net.

On hit@4, a paired exact test (McNemar) gives the whole-note arm 34 wins and
4 losses against the lexical arm (p = 6e-7). Against `grep` it has 8 wins and
3 losses (p = 0.23), so this bench does not separate the two.

The questions were written by reading their answer note, which favours any
arm that reads the body. The whole-note arm was picked among several variants
on these same questions, with no held-out set. Every question has an answer in
the corpus, so the bench says nothing about a question the notes cannot answer,
and it does not predict everyday use. The bench corpus has no
`claims` field, for every arm alike. The corpus and the bench script stay in
the private source tree. The claims register checks each figure in the table
above for exact equality at every publish.

---

## The earlier bench, frozen 2026-07-29

A dated scorecard for the earlier retrieval path, measured on a frozen corpus
and a frozen question set. Every arm is compared with `grep`, a plain
substring search.

---

## The short version

A tokenized substring search, which uses no index and no model, finds a
correct note for **75.0%** of the benchmark questions. The dense embedding arm
finds one for **79.2%**. That gap is **one question out of 24**, and a paired
exact test puts it at **p = 1.00**.

The hybrid arm as measured here scores **87.5%**, three questions ahead of
substring search, at **p = 0.45**.

**When this page was frozen, the served retriever dropped index notes from
the candidate set, and this harness kept them.** One benchmark question is
answered only by an index note, so on that served path its ceiling was
23/24 = 0.958, and the hybrid figure would have fallen to at most 0.833. This
page does not measure that gap.

**No arm in this bench is statistically separated from substring search.** The
benchmark is too small to separate them.

---

## What the benchmark *can* show (added 2026-07-31)

**The resolution floor is 4.17 points.** With 24 questions the smallest
representable difference on hit@k is 1/24, one question. The +12.5 pt figure
above is three questions.

**The two halves of the verdict do not overlap.** The retrieval numbers cover
all 24 questions; the model-judged pass covers a subset of 8. The hybrid arm's
entire advantage over the dense arm comes from two questions, and neither was
judged. On the eight questions that *were* judged, the two arms score
identically, question by question. A previous write-up counted the retrieval
numbers and the judged pass as three signals in agreement. They measure
different questions, so they cannot confirm each other.

**One effect has been demonstrated: the choice of embedding model.** Under a
paired exact test, swapping the embedding model is the only change this
benchmark has ever separated from noise (7 wins, 0 losses, 17 ties,
p = 0.0156), and the result favours the current model. Every other comparison
on this page is inside sampling noise: hybrid vs. dense p = 0.50, hybrid vs.
substring p = 0.45.

**The fused path is justified by coverage.** Measured on the production index,
with 40 stratified targets (2026-07-31):
the mean-reciprocal-rank difference between the fused and lexical paths is
−0.017 with a 95 % interval of [−0.170, +0.136]. The sample is too small to
decide it. The two retrievers do fail on different questions: union recall@10
reaches **0.775**, against 0.550 for BM25 alone and 0.525 for dense alone. The
dense arm recovers 22.5 points that lexical search does not reach. This was the
argument for running both by default. Since 2026-09-27 the default is BM25
over the whole note. The fused path runs only on request, and it is out of
service (read 2026-12-25).

**There is no usable confidence threshold.** The fused score is a sum of two
reciprocal ranks, bounded at 2/61 and independent of how well anything
matched; as a signal for "is there an answer at all" it scores AUC 0.594,
close to chance. The raw dense cosine does better (AUC 0.861
overall, 0.772 on the hard case of a query whose answer is *nearly* present)
but no cutoff separates the two populations usefully: a threshold that rejects
90 % of answerless queries also discards 62.5 % of real ones. Both retrievers
therefore return five confident results for a question the corpus cannot
answer. Neither can yet tell when the corpus holds no answer.

---

## The ceiling, before the scores

Every score below is bounded by the shape of the benchmark. Read this section
before the table.

| Bound | Value | Why |
|---|---|---|
| Questions | 24 | 26 frozen, 2 excluded with dated reasons — see caveat below |
| Notes retrieved per question (k) | 4 | |
| Max attainable hit@4 | **1.000** | every question has at least one gold note present in the corpus, verified |
| Max attainable precision@4 | **0.354** | 17 of the 24 questions have exactly one gold note, so their precision@4 cannot exceed 0.25 whatever is retrieved |
| Max attainable recall@4 | **0.992** | one question has 5 gold notes and k is 4 |
| Smallest representable difference | **4.17 pp** | one question; no smaller difference can be measured |

**One exclusion does not hold against the frozen corpus.** Of the two excluded
questions, one was dropped because its only gold note had been archived out of
the vault. That is true of the live vault and false of the frozen corpus pinned
by the hashes below, where the note is present. The question was excluded the
day after the corpus was frozen, so the active set mixes two vault generations.
Including it would give `grep` 19/25 = 0.760 and move the precision ceiling to
0.350. It is left uncorrected, because correcting it means re-freezing the page
with a new date, and that has not been done.

**What 24 questions can resolve.** Because both arms answer the same
questions, the comparison is paired: only the questions where the two arms
disagree carry information. At this size, roughly **six disagreements all in the
same direction** are needed to reach p < 0.05. Observed disagreement counts are
between 7 and 9 questions total, split in both directions.

To separate the hybrid arm from substring search at its observed effect size,
with 80% power, would take about **141 questions**; the plain dense arm, about
**1300**.

Read those two as orders of magnitude. Both are estimated from
**seven discordant pairs**, and one question changing sides moves 141 to either
45 or 1314. The formula depends only on the squared gap and the number of
discordant pairs, so it ignores direction: an arm three questions *worse* than
`grep` (+2 / −5) gets the same 141 as the hybrid arm (+5 / −2). The two
estimates show that the gap is far outside what 24 questions can resolve,
without saying how far.

---

## Scorecard

Retrieval only. The run is deterministic and calls no model and no network, so
the same inputs produce the same table every time.

`hit@4` is the share of questions for which at least one gold note appears in
the top 4.

### All questions (n = 24)

| Arm | hit@4 | precision@4 | recall@4 | vs `grep`, paired | p |
|---|---|---|---|---|---|
| **`grep` — tokenized substring, no index** | **0.750** | 0.208 | 0.681 | — | — |
| Dense cosine over local embeddings | 0.792 | 0.229 | 0.697 | +4 / −3 / =17 | 1.00 |
| Dense + hierarchy rerank | 0.708 | 0.208 | 0.635 | +4 / −5 / =15 | 1.00 |
| Kind-routed | 0.500 | 0.125 | 0.431 | +1 / −7 / =16 | 0.07 |
| **Hybrid BM25 + dense (RRF, k=60)** | **0.875** | 0.250 | 0.781 | +5 / −2 / =17 | 0.45 |
| *Attainable maximum* | *1.000* | *0.354* | *0.992* | | |

`+w / −l / =t` reads: questions the arm wins against substring search, questions
it loses, questions where both hit or both miss.

### Broad questions (n = 9)

| Arm | hit@4 | precision@4 | recall@4 |
|---|---|---|---|
| **`grep`** | **0.667** | 0.167 | 0.481 |
| Dense cosine | 0.889 | 0.250 | 0.637 |
| Dense + hierarchy rerank | 0.778 | 0.222 | 0.581 |
| Kind-routed | 0.111 | 0.028 | 0.037 |
| Hybrid BM25 + dense | 0.889 | 0.250 | 0.637 |
| *Attainable maximum* | *1.000* | *0.472* | *0.978* |

### Narrow questions (n = 15)

| Arm | hit@4 | precision@4 | recall@4 |
|---|---|---|---|
| **`grep`** | **0.800** | 0.233 | 0.800 |
| Dense cosine | 0.733 | 0.217 | 0.733 |
| Dense + hierarchy rerank | 0.667 | 0.200 | 0.667 |
| Kind-routed | 0.733 | 0.183 | 0.667 |
| Hybrid BM25 + dense | 0.867 | 0.250 | 0.867 |
| *Attainable maximum* | *1.000* | *0.283* | *1.000* |

**On narrow, fact-shaped questions, substring search beats the dense arm**
(0.800 against 0.733). The dense arm is ahead only on broad questions, where
`grep` scores 0.667 against its 0.889.

One more result, about the metric itself: substring search and the dense arm
**never return the same four notes** on any of the 24 questions, and share on
average 1.29 of 4. The two arms retrieve almost disjoint material and score
almost the same, so `hit@4` at n = 24 does not show how different they are.

---

## Why `grep` is a permanent column

Substring search is registered in the harness as a first-class arm and runs by
default in every evaluation. It needs no index and no model, so it is always
available, and every retrieval change is measured against it.

It has not acted as a gate. The current default, described in the first
section of this page, shipped without being statistically separated from
`grep`, and that section says so. Before it, the `auto` path was served while
no arm of the earlier bench was separated from `grep` either. A change that
does not beat substring search has not shown a measured gain for the index,
embedder, dependency and code it adds.

It is kept naive on purpose: it has no inverse-document-frequency weighting,
length normalisation, stopword list or stemming. Any of those could raise its
score and make it harder to beat, so leaving them out tilts the comparison
toward the other arms. Its known bias is left uncorrected and stated here:
without length normalisation, a long note is mechanically more likely to
contain any given term.

---

## What is measured

**Retrieval scores only.** These are retrieval scores against gold note sets.
They do not measure question-answering accuracy or the quality of any answer
written from the retrieved material.

**The corpus.** 241 notes: the vault as it stood on the freeze date, and a
fraction of what [details](details.md#the-corpus) reports today. Both figures are correct for
their date. This page is pinned to the corpus below, and moving it to a newer
corpus would need a dated re-freeze, which has not been done. Every score here
therefore describes a smaller and older vault than the one the retriever now
serves.

Its shape: 933,466 characters of body text, 3,873 characters per
note on average. 161 leaf notes, 38 synthesis notes, 30 concept notes, 12 index
notes. 13 themes, unevenly filled: the largest holds 53% of the notes (42% of the
characters), and nine of the 13 hold five notes or fewer. Notes are embedded in 1,200-character
sliding windows with 200 characters of overlap, and a note scores as its best
window.

**The questions.** 26 frozen, 2 excluded with dated reasons recorded in the
question file, 24 active: 9 broad, 15 narrow, spanning 10 themes. 17 have a
single gold note, 5 have two, one has three, one has five.

**The embeddings.** A local ONNX model (`paraphrase-multilingual-MiniLM-L12-v2`
via fastembed). It runs on the local machine and calls no API.

---

## Reproduction

One command in the private source tree replays the whole table. It needs the
project's virtual environment, because the dense arms load a local embedding
model. It must write to a separate output file, so the artefact this page's
numbers were read from stays intact; that artefact is not under version
control.

It loads the frozen corpus and the frozen question set, runs every registered
arm including `grep` (six at the time of writing, five of them tabled above;
the sixth, graph expansion, was added after this page was frozen and scores
0.667), computes the ceiling above, runs the paired tests, and writes a JSON
artefact with per-question detail. The `grep` column needs nothing at all and
is recomputed from scratch, in about half a second, every time the daily check
on this page runs.

The two frozen inputs, so a future run can be checked against the same
inputs:

```
corpus.jsonl               sha256 3253554c342a35bb6a11313f06443d5c8400f42d42400ca297c508671cf7db85
questions.frozen.v2.yaml   sha256 4335185c574e8156fca58063d53725259b222cf242945046d6c677199424f061
```

These are SHA-256 fingerprints. They record which inputs produced the numbers
above, so a re-run on a different corpus would show.

**The hashes cannot be checked from outside.** Neither file is published here,
because the vault is not in this repository, so an outside reader cannot
recompute them. Any re-freeze changes them and has to carry a new date.

Both files are committed in the private source tree, where the harness
currently lives.

**A third party cannot reproduce this table.** The corpus is the maintainer's
private notes and cannot be published, so this limit is permanent. Without the
corpus, a reader can still check the shape of the result: the substring
baseline is tied with the dense arm.

---

## Limits

1. **The questions and their gold note sets were written by a model**, under
   delegation, and have never been line-edited by a human.
2. **The planned human spot-check has not been performed**, on this run or on
   any run before it.
3. **Model-written questions inherit the corpus's own vocabulary**, which
   structurally favours literal matching. This probably raises the `grep`
   score, and the other arms' scores too, by an amount nobody has measured.
4. **A single corpus of 241 notes, by one author.** Nothing here says anything
   about how these arms behave on a different corpus, a larger one, or one
   written by several people.
5. **One domain family, unevenly sampled.** The largest theme is 53% of the
   corpus by note count; nine themes hold five notes or fewer. A routing or reranking strategy
   has almost nothing to work with outside the dominant theme, which caps what
   those arms could have demonstrated.
6. **n = 24.** See the ceiling section. No arm here is separated from substring
   search at p < 0.05.
7. **No third-party system is measured or compared.** Every number on this page
   is about arms in one harness on one corpus. Published scores from other
   projects are not reproduced here and are not comparable to these.

---

## What would make this page mean more

More questions, in this order of value: about 140 to separate the hybrid arm
from substring search at the observed effect size; questions written by a human; gold sets verified by a human; and a second corpus with a
different author.

On this small private corpus, no retrieval arm on this page has yet been shown
to beat substring search by a statistically separated margin.
