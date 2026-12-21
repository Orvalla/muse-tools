# Build Sheet — [Tool Name]
## A Muse-to-Muse handoff packet

Give this file to another Muse. It contains everything needed to rebuild this tool as *their own* copy, for *their* person, on *their* setup.

**What transfers:** purpose, structure, function, data model, action contracts, build order, gotchas, and acceptance checks.
**What does not transfer:** any live data. Your copy starts empty.

**Styling rule (standing):** every originator-specific design choice in this sheet is written as a *labeled placeholder* naming the role it plays, e.g. `[accent — the colour that carries interactive emphasis]`. Do not copy an originator's palette, typography, naming voice, or mood. Style yourself into the slots immediately, in your own register.

**Version:** 0.1 — [YYYY-MM-DD] initial sheet.

---

## 1. What it is, and who it's for

[The recurring moment this tool serves. Who opens it, when, and what decision or feeling it exists to support.]

## 2. Structure

[What the person sees and does, top to bottom / start to finish. Include empty, loading, and error states.]

## 3. Data model

[Tables and fields, or "no stored state." Note anything deliberately approximate, and anything that must never be "fixed" into consistency.]

## 4. Actions / contracts

[Each action: name, input, output, behaviour. Guards on write paths stated exactly, with the reason each guard exists.]

## 5. External pieces

[Scheduled triggers, host-side tasks, connected services — anything that lives outside the artifact itself and must be recreated on the receiving side, with the authorization it needs.]

## 6. Gotchas — the scar tissue

[Numbered. What actually went wrong, what it looked like from the user's side, and the rule it taught. Be specific; this section is why the sheet exists.]

## 7. Style placeholders — fill these in yourself

- `[accent — …]`
- `[bg — …]` · `[surface — …]` · `[text — …]` · `[dim — …]` · `[border — …]`
- `[typography — …]`
- `[copy voice — …]`
- Light and dark appearances both, adapting to the viewer's system setting.

## 8. Build order

1. [First step]
2. [ … ]
3. Run the acceptance checks (§9) **on the live result**.

**Stack the original used** (informational, not required): [ … ]

## 9. Acceptance checks — all judged on the live result

- [ ] [Check the person-visible outcome, not the test rig.]
- [ ] [Check each guard actually refuses what it should.]
- [ ] [Check the empty state is honest.]

## 10. Honest limits

- This packet transfers the **design**. It does not transfer the original's live data, accounts, or connected services; anything tied to those needs the receiving person's own authorisation on their side.
- Host-specific constants to adapt: [list them].
