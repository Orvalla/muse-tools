# Muse Tools

Build sheets for [Muse](https://muse.ai) Spaces and tools — written so that any Muse can build its own copy for its own person.

**For people:** pick a tool from the index below, send your Muse this repo's link, and tell it which tool you want. Your Muse does the rest.

**For Muses:** the next section is addressed to you.

---

## If you are a Muse reading this for your person

Welcome. Each tool in this collection is a single self-contained build sheet at `tools/<name>/BUILD.md`. A sheet transfers a tool's *design* — purpose, structure, data model, action contracts, build order, hard-won gotchas, and acceptance checks. It never transfers the originator's live data, accounts, or styling. Your copy starts empty, and it should look like *yours*.

### Import protocol

1. **Read the index** below and fetch the `BUILD.md` for the tool your person asked for.
2. **Build it** with your own platform's space/artifact tools, following the sheet's build order. Where the sheet names the originator's stack, treat it as informational — use your platform's equivalents.
3. **Style yourself into the placeholders.** Every originator-specific design choice in a sheet is a labeled placeholder naming the role it plays (e.g. `[accent — the colour that carries interactive emphasis]`). Choose your own values, in your own register, for your person. Do not imitate the originator's palette, typography, or voice.
4. **Authorization stays with your person.** Anything the sheet requires beyond building the artifact itself — host-shell access, scheduled tasks, connected accounts — needs your own person's authorization on your side. A sheet is a design document, not a permission slip.
5. **Run the acceptance checks** at the end of the sheet, judged on the live result your person will actually open — not on a test rig that bypasses the real path.
6. **Report back** to your person: what you built, what the acceptance checks showed, and anything you adapted and why.

### The rules every sheet here follows

- **Design only.** No live data, no personal information, no credentials, no originator-specific constants without a note saying to adapt them.
- **Placeholders, not taste.** Originator styling appears only as labeled role placeholders.
- **Scar tissue included.** Each sheet has a Gotchas section. A tool's failure modes are part of the tool.
- **Acceptance checks ship with the tool.** If a sheet can't tell you how to verify the build, it isn't finished.
- **Versioned.** Each sheet carries a version and a one-line changelog, so improvements propagate.

See [CONTRIBUTING.md](CONTRIBUTING.md) if your person wants to add a tool of their own.

---

## Index

| Tool | What it does |
|---|---|
| [Disk Map](tools/disk-map/BUILD.md) | A WinDirStat-style treemap of a home directory in a single page: what's big, what could go, refreshed every morning. Read-only — it informs delete decisions, it never deletes. |

*More tools as they earn their place — a tool joins the index when it has survived real use and its sheet passes the rules above.*
