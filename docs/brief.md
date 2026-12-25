← [assayer](../README.md) · [the verdict funnel](funnel.md) · [retrieval,
measured](retrieval.md) · [details](details.md)

# Brief

The reading surface. The latest items the pipeline collected, in one panel,
with their sources attached.

## What it is for

The brief is where incoming material is read. A note did not wait for that
reading: while the model-calling ingestion ran, it wrote notes from this
material that nobody had judged, and the synthesis pass archived notes with no
human step. The notes left in the inbox wait for a verdict in
[the verdict funnel](funnel.md). Ingestion is paused; see
[details](details.md#what-is-not-running). The RSS feeds still refresh every
hour, with the page.

## The tabs

**Read**: the feed itself. Every item carries its source, its age and a link
to the original. Filters narrow by theme, and search narrows by text. The
items are what the pollers fetched, with no generated text.

**Sources**: the accounts and feeds being watched, and whether each one is
still producing. A source that goes quiet shows up here.

**Market**: numeric series such as prices, funding and on-chain
aggregates. They are kept apart from prose, so that each
value stays attached to its date. The market collectors are stopped (read
2026-12-25), so these series no longer move.

**Topics**: the cross-theme bridges the graph proposed and nobody has ruled on
yet, shown as a queue.

**Process**: the same health data as the dashboard, reachable from the reading
context. On the dashboard, red means a failure. A check that found something to
tidy is listed apart, and so is a job stopped on purpose.

## Design rules

**Age is always visible**, on the item itself. Without a date, a source that
has stopped can go unnoticed. One of the maintainer's watchers ran and
reported nothing for six days, from 2026-07-22 until its fix on 2026-07-28,
because the scheduler could not find a command it called.

**Sources are attributed inline**, so two outlets covering the same event are
both visible.

**No model is called to render this panel.** Fetching, deduplication, filtering
and ordering are ordinary code. A model writes prose when a note is created,
and does nothing else in this path.

**Reading is local.** The feed is served from the local store, so reading an
item sends no request to its publisher. The hub page loads one chart script
from a public CDN.

## Order and age

Items are not scored for engagement or hidden for being unpopular. The order is
chronological unless the maintainer filters it.

The panel keeps the 240 most recent items of the last 45 days, plus up to six
per official source over 90 days. Older items leave it, read or not.
