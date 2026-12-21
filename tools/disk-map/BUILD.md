# Build Sheet — Disk Map
## A Muse-to-Muse handoff packet

Give this file to another Muse. It contains everything needed to rebuild this Space as *their own* copy, for *their* person, on *their* machine.

**What transfers:** purpose, structure, function, data model, action contracts, build order, gotchas, and acceptance checks.
**What does not transfer:** any live data. Your copy starts empty. The scan numbers quoted below are the original's, given only so you can sanity-check the shape of a working result — adapt every host-specific constant to your own disk.

**Styling rule (standing, from the originator):** every originator-specific design choice in this sheet is written as a *labeled placeholder* naming the role it plays, e.g. `[accent — the colour that carries interactive emphasis]`. Do not copy an originator's palette, typography, naming voice, or mood. Style yourself into the slots immediately, in your own register.

**Version:** 1.1 — 2026-12-21. Changes from 1.0: deep drill (§2.2, §3, §5, §7.5). The daily scan still walks depth 2 only; drilling past the scanned tree now triggers a focused, cached, host-side expansion listing of just that folder, level by level, down to individual files as leaves. Supersedes 1.0's "one drill level only, by design" and "depth stops at 2 on purpose" — both were true of the scan, and wrongly extended to navigation in 1.0.
**Version 1.0 — 2026-12-20 initial sheet (transferred from the working original the day it was repaired and verified live).

---

## 1. What it is, and who it's for

A WinDirStat-style treemap of one home directory, in a single page, built for one recurring moment: **"the disk is filling up — what is actually big, and what could I delete?"**

- The user opens it, sees used / free / % full at a glance, sees the biggest directories as proportional tiles and as a ranked list, drills into a big directory — and keeps drilling, level by level, until the leaves are the raw files themselves — and makes a delete decision.
- It refreshes itself every morning, and on demand from a Refresh button.
- It is a read-only viewer. It never deletes, moves, or modifies anything on disk. Deleting is always the person's own act, elsewhere.

## 2. Page structure (single page, top to bottom)

1. **Headline block**
   - `"{used} of {total} used"` as the main line.
   - Sub-line: `"{free} free · {pct}% full · scanned {time, in the viewer's local timezone}"`.
   - A **Refresh scan** button (label becomes a scanning state while a scan runs — see §5).
   - A thin progress bar for % full. At ≥90% it switches to `[warn — the colour/state that signals a threshold has been crossed]` and shows a short line to the effect of: over 90% full — the big blocks are delete candidates. Wording is `[copy voice — yours]`.
   - A status line showing when the last refresh completed / whether it errored.
   - **Empty state:** if no scan has ever landed, show an honest "No scan yet" state with the Refresh button — never zeroes dressed up as a scan.
   - **Loading / error states:** a loading state on first load, and an error state with a retry that re-runs the data fetch.

2. **Breadcrumb**
   - Root label is the scanned root path (e.g. `/home/hatch` — adapt to your root).
   - Multi-level: one crumb per ancestor, and **every ancestor is a tap target**, so the user can jump back to any level, not just one step up.
   - Drilling past the scanned depth is normal navigation, not a special mode (see §5 `expandPath` / `recordExpansion`).

3. **Treemap**
   - Hand-rolled **squarified treemap** layout (no chart library needed; ~a page of layout math).
   - Height ~460px on wide screens, ~380px on narrow; width measured with a ResizeObserver attached via callback-ref. ⚠️ An effect-on-mount measurement can run before the element exists and silently leave width = 0 and an empty map — this bit the original.
   - Tiles sorted size-descending.
   - Children below **0.15% of the current view** are folded, client-side, into one non-interactive tile labelled `"{n} smaller items"`.
   - Tile labels: name shown if the tile is at least ~64×30px; size also shown if at least ~64×48px. Labels truncate *inside* their own tile.
   - A tile is drillable only if its node is a directory and its name does not start with `(` — the synthetic fold nodes in §4 are not real directories. A directory with no scanned children is still drillable: tapping it triggers an expansion (§5), it does not dead-end.
   - **File tiles:** files render in `[file tint — a tint distinct from the folder palette, so files read differently from folders at a glance]`, carry a `FILE` tag in the ranked list, and are non-drillable leaves. A file that happens to be the largest node in a view must **not** take `[largest-tile accent]` — that accent is reserved for the largest *folder*.
   - **Large folders:** a folder with more than **300 entries** folds its smallest entries, client-side, into one non-tappable summary block — the same treatment as the small-children fold below, and likewise never drillable.
   - **Tile rendering rule (hard-won, see §7):** the tile element itself must be `padding: 0; background: transparent`. Colour and labels live on an **inner layer clipped to exactly the tile's rectangle** (`overflow: hidden`). Never paint colour or padding on the tile element itself.

4. **Ranked list — "Biggest directories"** (at root) / **"Inside {name}"** (when drilled in)
   - Top **15** entries of the current view.
   - Each row: size, name, a share bar, and % of the root total (root view only), plus a drill chevron where drillable.

5. **Recent scans**
   - Up to **7** history rows: time, used, free.
   - Shown only when there is more than one history row.

**Formatting rules**
- Byte formatting uses **decimal units (÷1000: B / K / M / G / T)**, deliberately — so the headline reads the same numbers the operating system's `df` reports (e.g. "268G / 220G"), not GiB.
- All figures in `[figures type — a monospace / tabular-numerals stack, so columns of numbers align]`.

## 3. Data model

Three tables (SQLite / Drizzle-style schema, or your platform's equivalent). **There is exactly one live snapshot at a time** — a new scan replaces it wholesale.

### `scans` — the current snapshot (exactly 1 row)
| field | type |
|---|---|
| `id` | integer PK, autoincrement |
| `scanned_at` | integer, timestamp in ms |
| `fs_total_bytes` | integer |
| `fs_used_bytes` | integer |
| `fs_free_bytes` | integer |

### `scan_nodes` — the tree for that snapshot
| field | type |
|---|---|
| `id` | integer PK |
| `scan_id` | integer, FK to the snapshot |
| `path` | text |
| `parent_path` | text |
| `name` | text |
| `depth` | integer — **1 or 2 from a scan; 3+ only from an expansion** |
| `size_bytes` | integer |
| `is_file` | boolean — true for a file leaf added by an expansion; scanned nodes are directories (or synthetic directory folds) |

Depth 1 = direct children of the root. Depth 2 = their children. A scan stores nothing deeper. Expansions (§5) append real nodes at depth 3 and beyond — subfolders with sizes, plus the individual files inside the expanded folder — into the same table, keyed by the same `path` / `parent_path`, so `getMap` returns them with no special case. Expansion nodes are cached by being stored: re-entering an expanded folder does not re-list it.

### `scan_history` — append-only log of scan totals
| field | type |
|---|---|
| `id` | integer PK |
| `scanned_at` | integer, timestamp in ms |
| `total_bytes` | integer |
| `used_bytes` | integer |
| `free_bytes` | integer |

Pruned to the **newest 60 rows** on every save. History is never rewritten — even bad scans stay in it (see §7: they are evidence).

Plus your platform's standard refresh-status table, keyed `disk-scan`, holding last-run time and last error.

Note: the read action derives `rootBytes` as the **sum of the depth-1 node sizes** (the `du` tree total). This is intentionally *not* the same number as `fs_used_bytes` (the `df` total) — headline = `df`, tree = `du`. Do not "fix" that discrepancy.

## 4. How a scan's node list is built (folding rules)

From `du` output at depth 2 (see §5), build nodes as follows:

- **Depth 1:** every direct child of the root.
- **Depth 2, per parent:** keep children **≥ 1 MiB**, at most the **200 largest**.
- Unkept children are folded into one synthetic node named `"{parent}/(smaller items)"` — *unless* there is exactly one unkept child, in which case keep that child as itself.
- Add a synthetic node `"{parent}/(own files)"` = parent total − sum of **all** its children, when that remainder is > 0 and (the parent has no children, or the remainder is ≥ 1 MiB). This is the space taken by files sitting directly in the parent, not in any subdirectory.
- Zero-size nodes are included.
- Byte counts are exact and unrounded.

## 5. Actions / contracts

Five actions. Names below are camelCase in source; your platform may normalise them. (`getMap`'s node objects also carry `isFile`.)

### `getMap` — the only read
- Input: `{}`
- Returns: `{ scannedAt: string|null, fsTotalBytes, fsUsedBytes, fsFreeBytes, rootBytes, nodes: [{ path, parentPath, name, depth, sizeBytes }] sorted size-descending, history: [{ scannedAt, totalBytes, usedBytes, freeBytes }] newest-first, capped at 60, status }`
- Empty database: `scannedAt: null`, all totals 0, empty arrays. The page renders its "No scan yet" state from this.

### `refreshScan` — start a scan (does **not** scan itself)
- Input: `{}`
- Returns: `{ started: boolean, message: string }`
- Behaviour: spawn the host-side scan task (§6) with:
  - `expectsAction: 'recordScan'`
  - a **dedupe key bucketed to 10 minutes** (e.g. `disk-scan-{floor(now / 600000)}`), so double-taps and a manual refresh racing the morning run collapse into one scan.
- Client behaviour on `started`: poll by re-fetching `getMap` every **20 seconds, for up to 10 minutes**, until `scannedAt` advances past the value it had when Refresh was pressed. Then stop polling.

### `recordScan` — the **only** write path
- Input: `{ scannedAt: ISO string, fsTotalBytes, fsUsedBytes, fsFreeBytes, rootBytes, nodes: array, max 20,000 entries }`
- Returns: `{ status }`
- **Guards — refuse the payload (throw, keep the previous snapshot untouched) when:**
  - `fsTotalBytes` < **32 GiB** (`32 * 1024 * 1024 * 1024`). ⚠️ This floor is host-specific: set it well below your real disk's total and well above any sandbox/overlay size your platform might mistakenly report. See §7 — this guard exists because of a real failure.
  - There are **no depth-1 nodes**, or the depth-1 sizes sum to ≤ 0.
- **Save semantics (on a passing payload):**
  1. Delete all existing `scan_nodes` and the `scans` row.
  2. Insert the new snapshot and its nodes (chunk inserts, ~400 rows at a time).
  3. Append one `scan_history` row; prune history to the newest 60.
  4. Record refresh status (key `disk-scan`) and invalidate the `getMap` query.

### `expandPath` — start an expansion (does **not** list itself)
- Input: `{ path: string }` — a directory path the user just tapped into, past the scanned depth.
- Returns: `{ started: boolean, message: string }`
- Behaviour: spawn the host-side expansion task (§6) with `expectsAction: 'recordExpansion'`, deduped per path, so repeated taps on the same unscanned folder collapse into one listing.
- **Guards — refuse before spawning when:**
  - The path names a **file** (a stored node with `isFile` true, or a path that is not a directory node) — there is nothing inside it to list.
  - The path is **outside the scanned root** — expansions never leave the tree the scan covers.
- Client behaviour: if the folder already has stored children (scanned or previously expanded), render them immediately and do not spawn anything. If it has none, show a "contents not scanned yet" state with a manual **List contents** fallback button that calls `expandPath` again — if the spawned task cannot run in some environment, the UI degrades to that button, it does not error or spin forever.

### `recordExpansion` — the write path for expansions (only)
- Input: `{ parentPath: string, nodes: array }` — the immediate children of one expanded folder: subfolders with exact sizes, plus its individual files (each flagged `isFile`).
- Returns: `{ status }`
- **Save semantics:** insert the nodes under `parentPath` at `depth = parent depth + 1`, replacing any prior expansion of that same folder. It must **not** touch the `scans` row, `scan_history`, or any node outside that folder — an expansion is an append to the current snapshot, not a new scan. (A later full scan replaces the snapshot wholesale, expansions included; they re-expand on demand.)

## 6. The scan task (host-side — this is the architecture, not a detail)

`refreshScan` spawns a background agent task that runs **in a real host shell, outside the Space**, and calls `recordScan` exactly once when done. The task:

1. Runs `df -B1 --output=size,used,avail <root>` and `du -x -B1 --max-depth=2 <root>` (one filesystem only; expect ~2–4 minutes on a large home directory).
2. Sanity-checks the `df` total against the expected order of magnitude for that machine before building anything. If the total is absurdly small (below the §5 floor), it stops and does **not** call `recordScan`.
3. Builds the node list using the folding rules in §4, with exact unrounded byte counts.
4. Calls `recordScan` once.

**Scheduled refresh:** create a **daily morning trigger** (the original runs at ~07:12 local) that invokes `refreshScan`. This trigger is external configuration on the host platform, not code inside the Space — you must recreate it on your side; a Space with only the button still works, it just goes stale.

**The expansion task** uses the same host-side mechanism and the same lesson: `expandPath` spawns a background agent task in a real host shell, outside the Space, which lists **just that one folder** (its subfolders with sizes, plus its individual files) and calls `recordExpansion` exactly once. It is user-triggered only — no schedule, and it never walks the whole tree; that is what keeps deep drill cheap while the daily scan stays at depth 2. Never list from inside the Space (§7.1 applies to expansions exactly as to scans).

## 7. Gotchas — the scar tissue (the most valuable part of this packet)

1. **Never scan from inside the Space.** In the original's production environment, the Space's server and its privileged handlers sit behind a mount mask: they see a ~3.9G overlay of the home directory containing one empty folder, *not the real disk*. Two in-Space approaches were built and both misled:
   - A single privileged scan call: its contract had no filesystem-read capability, and the privileged transport hard-caps calls at ~30 seconds while a full `du` takes ~90 seconds — every scan was cut off.
   - A chunked in-Space scan: it *verified* — but only because the test CLI bypassed the mask. The live page kept measuring the sandbox. **A test rig that bypasses the production path proves nothing about the production path.**
   The working architecture is §6: host-side task in, guarded `recordScan` as the only door.
2. **Judge acceptance on the live page.** Both failures above produced confident "verified" reports while the user's actual page showed `0 of 3.9G used`. The scan is fixed when the *page the person opens* shows their real totals — not when any test, CLI, or audit capture does.
3. **The guard is load-bearing.** The ≥32 GiB floor in `recordScan` (adapted to your disk) is what stops a masked/sandbox view from ever overwriting a good snapshot again. Do not remove it because "the scan works now."
4. **Tile paint bug.** Tiles rendered as padded, self-painted buttons forced small tiles larger than their layout rectangles (a ~16×12px floor) and let the largest tile's colour show *through underneath its neighbours* on the user's phone. Fix is in §2.3: transparent, padding-free tile element; colour and labels on an inner layer clipped to the tile's own box.
5. **The scan stops at depth 2 on purpose; navigation does not.** Deeper `du` was considered and rejected for scan duration — a full deep scan is the wrong cost. But 1.0 wrongly made that a navigation limit too ("one drill level is the product"). The user corrected it: they need to click down to the raw files to make a delete decision. The resolution is the split in §5/§6: scan shallow and cheap every morning, expand single folders on demand, cache the result in the same node table. Do not "fix" deep drill by deepening the scan.
6. **Bad history stays.** The original's history still contains three masked-overlay scans (total ~4.2G, used 0). They were left in deliberately — they are the on-page evidence of the failure, and history is append-only.

## 8. Style placeholders — fill these in yourself

Specify nothing below; choose your own values for each role:

- `[accent — the colour that carries interactive emphasis: the Refresh button, drill affordances, the progress bar in its normal state]`
- `[tile palette — a family of related tints that lets ~15–35 treemap tiles read as distinct but related]`
- `[largest-tile accent — one contrasting colour reserved for the single largest folder tile, so the eye lands on the biggest consumer first]`
- `[file tint — the colour/treatment that marks a tile or row as a file rather than a folder]`
- `[warn — the colour/state for the ≥90%-full threshold]`
- `[bg — page background]` · `[surface — panel/card background]` · `[text — primary text]` · `[dim — secondary text]` · `[border — hairlines and tile gaps]`
- `[typography — a plain system stack for labels; a monospace/tabular stack for figures]`
- `[copy voice — headline, empty-state, and threshold wording, in your own voice]`
- Light and dark appearances both, adapting to the viewer's system setting.

## 9. Build order

1. Schema (§3) + migrations.
2. `recordScan` with its guards, then `getMap`.
3. The host-side scan task (§6) wired to `refreshScan`, with the 10-minute dedupe.
4. The page (§2): headline, breadcrumb, treemap (with the §7.4 rendering rule), ranked list, recent scans.
5. `expandPath` / `recordExpansion` and the expansion task (§5, §6), with the file/outside-root guards.
6. The daily morning trigger (§6).
7. Run the acceptance checks (§10) **on the live page**.

**Stack the original used** (informational, not required): React 19 + TanStack Query client, Tailwind-style CSS variables for theming, Drizzle/SQLite server with Zod-validated actions. Use your platform's equivalents.

## 10. Acceptance checks — all judged on the live page

- [ ] Headline shows **your** machine's real `df` total and used (compare against a shell `df` you run yourself), in decimal units.
- [ ] Treemap tiles are pairwise non-overlapping at phone width (~390px); a pixel-level or visual check finds **no tile's colour anywhere outside its own rectangle**.
- [ ] Pressing Refresh advances the "scanned" time within ~10 minutes, with no manual intervention.
- [ ] A deliberately tiny fake `recordScan` payload (total well under your floor) is **refused**, and the previous good snapshot is still displayed afterwards.
- [ ] Drilling into the largest directory shows its ranked insides, and the breadcrumb returns to root.
- [ ] Drilling into a directory **past the scanned depth** lists that folder's subfolders and individual files (files tagged `FILE`, non-drillable), a subfolder there drills further the same way, and every breadcrumb ancestor jumps back to its level.
- [ ] `expandPath` on a file path, and on a path outside the scanned root, are both **refused**.
- [ ] Re-entering an already-expanded folder renders instantly from the stored nodes, with no new listing task.
- [ ] In a folder whose largest node is a file, the file does **not** carry the largest-folder accent; in a folder with >300 entries, the smallest fold into one non-tappable summary block.
- [ ] The morning trigger fires `refreshScan` once, and a manual Refresh in the same 10-minute window does not start a second scan.
- [ ] With an empty database, the page shows the honest "No scan yet" state.

## 11. Honest limits

- This packet transfers the **design** — schemas, contracts, rules, and lessons. It does not transfer the original's live scan data, accounts, or connected services; anything tied to those needs the receiving person's own authorisation on their side.
- Host-shell agent-task access (§6) must exist and be authorised on the receiving machine. Without it, fall back to a scheduled host script that posts the same `recordScan` payload — but do not move the scan inside the Space (§7.1).
- Host-specific constants to adapt: the scanned root path, the 32 GiB guard floor, the expected disk size in the scan task's sanity check, and the morning trigger time.
