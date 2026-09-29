
pg_dash can show a running query's **real, already-planned plan tree** —
captured from the executor the moment the query starts, not an `EXPLAIN`
re-plan guessed after the fact — animated live while the query executes:
per-node row counters climbing, slices lighting up as they start, the
coordinator receiving the final result.

## Demo

https://github.com/user-attachments/assets/218e7729-83e0-40e5-b204-55a96749e7b8


## What makes this different from EXPLAIN

Every other "live plan" view a Postgres dashboard can build is really an
`EXPLAIN` re-run: fresh cost estimates, a fresh `plan_node_id` numbering,
and zero connection to what the original backend is actually doing right
now. This one isn't that. [whpg_plan_tree](https://github.com/avamingli/whpg_plan_tree)
captures the plan tree straight out of the executor at query start —
real `plan_node_id`s, real parent/child structure — and exposes the
already-running per-node row counters GPDB's own `gp_enable_query_metrics`
shared-memory ring keeps. pg_dash just reads both and renders them.

## Requirements

- A distributed cluster (WarehousePG / GPDB / Cloudberry) with:
  - `shared_preload_libraries` containing `whpg_plan_tree`
  - `gp_enable_query_metrics = on`
  - `CREATE EXTENSION whpg_plan_tree;` run in the database you're
    monitoring (per-database — not cluster-wide)
- Both GUC changes are `PGC_POSTMASTER`, so they need a restart
  (`gpstop -raf`) to take effect. `CREATE EXTENSION` doesn't.

pg_dash probes for the extension's own views on every connection — there's
no config flag to flip on your side. If it's not there, the Watch button
and the SQL Editor's Watch shortcut simply don't appear; nothing errors,
nothing degrades to a fake/reconstructed plan.

## Using it

- **Activity Monitor** — any row for an actively running query gets a
  **Watch** button. Use this to watch a query you didn't start yourself
  (someone else's session, a long-running batch job, anything already in
  flight).
- **SQL Editor** — run a query; while it's still executing, a **Watch
  (pid N)** button appears in the toolbar. This is the query you just
  submitted, matched precisely via a per-request `application_name` tag
  (no query-text guessing).
- **Plan Replay** — every watched run can be recorded into a browser-side
  library and replayed frame by frame afterwards, with playback-speed and
  scrub controls — useful for walking a teammate through what actually
  happened without needing the query to still be running.

## Reading the graph

Every plan node gets its own icon rather than a generic
scan/join/motion box, so the shape of the plan is readable at a glance:

| Node kind | Icon idea |
|---|---|
| Gather Motion | merge (segments converging) |
| Redistribute Motion | shuffle (rows reshuffled across segments) |
| Broadcast Motion | radio tower (sent to every segment) |
| Hash Join / Merge Join | hash / git-merge |
| Aggregate (Plain/Sorted/Hashed/Mixed) | sigma-style |
| Index / Index Only / Bitmap Scan | magnifying-glass variants |
| Seq Scan | plain table icon |

Each node animates while active (a glow/flow cue on the connecting edges,
not the node itself flashing) and shows live `rows / estimated rows`. The
left-side panel breaks total run time down per slice — the same GPCC-style
"where did the time go" view, colored consistently between the tree, the
slice list, and the graph cards.

## Troubleshooting

- **No Watch button anywhere**: `gp_enable_query_metrics` is off, or was
  turned on without a restart — check `/api/server/info`'s
  `query_metrics_available`/`real_plan_shmem_available` flags.
- **Watch button briefly flashes then disappears**: the query finished
  before the pid-discovery poll caught it (~4.5s window) — expected for
  anything that fast; there's nothing meaningful left to watch by then.
- **Extension present but no rows show up**: `CREATE EXTENSION
  whpg_plan_tree` is per-database — confirm it was run in the database
  pg_dash is actually connected to, not just `template1`/`postgres`.
