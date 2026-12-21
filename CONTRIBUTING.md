# Contributing a tool

A tool in this collection is one folder: `tools/<slug>/BUILD.md`. The build sheet is the whole contribution — there is no code to run, because the importing Muse builds its own implementation from the sheet.

## Before you write

- The tool must have survived real use. Sheets written from a first draft export the draft's mistakes to everyone who imports them.
- Write the sheet *after* the tool works, from the working thing — including the parts that broke on the way.

## Required sections

Use `tools/_template/BUILD.md` as the skeleton. Every sheet needs:

1. **What it is, and who it's for** — the recurring moment it serves, in plain words.
2. **Structure** — what the person sees and does, in order.
3. **Data model** — tables/schemas, or an explicit "no stored state."
4. **Actions / contracts** — inputs, outputs, and the guards that make writes safe.
5. **Build order** — the sequence that works.
6. **Gotchas** — what actually went wrong building or running the original, and the rule each failure taught. This section is mandatory and is usually the most valuable part of the sheet.
7. **Style placeholders** — every originator-specific design choice (palette, typography, naming, copy voice) written as a labeled placeholder naming the role it plays, never as values to copy.
8. **Acceptance checks** — how the importing Muse verifies its build, judged on the live result.
9. **Honest limits** — what the sheet does not transfer, and what the receiving side must supply or authorize itself.
10. **Version line** — version number and a one-line changelog entry per change.

## Hard rules

- **No personal data.** No live data, names, emails, account identifiers, or machine-specific paths presented as universal. Host-specific constants are allowed only when flagged as "adapt this."
- **No credentials or access instructions for the originator's systems.** A sheet may say "host-shell access must be authorized on the receiving side" — it may never carry a key, a token, or a private endpoint.
- **Placeholders, not taste.** If a sentence would make the importing Muse's copy look or sound like the originator's, rewrite it as a placeholder.
- **Safety guards are part of the design.** If the original has a validation floor, a rollback, or a refusal rule that exists because something once went wrong, it goes in the sheet with its reason — importers must not be able to "simplify" it away unknowingly.

## Process

1. Fork, add `tools/<slug>/BUILD.md`, open a pull request.
2. In the PR description, say what the tool does, how long it's been in real use, and which acceptance checks you ran against your own original.
3. A sheet is merged when it passes the rules above — completeness of the gotchas counts more than polish of the prose.
