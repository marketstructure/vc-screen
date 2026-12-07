# Sector annexes

Seed-stage categories have failure modes the general rubric cannot name. An annex sharpens the anchors for one sector: it tells the scoring agents what "strong" and "actively wrong" look like in that category, and adds sector-specific checks. It never changes the weights, never adds dimensions, and never alters the verdict bands — comparability across deals is the framework's whole point, and sector-specific scoring breaks it.

## Pattern

- Annexes live in `references/annexes/<sector>.md`.
- An annex loads when the company's category matches, and only then. Pass it in the context of the scoring agents whose dimensions it touches.
- An annex **may**: define what counts as strong or weak evidence in the sector; name the sector's specific red flags; add consistency checks to the model auditor; give worked examples of the 3–4 (actively wrong) vs 5–6 (unstarted but understood) bands.
- An annex **may not**: reweight, rescore on a different scale, add a pass code, or override the IC chair.
- Keep annexes short — a rubric addendum, not a textbook. If it exceeds ~80 lines it is becoming a second skill.

## Available annexes

| Annex | Category | Notes |
|---|---|---|
| `annexes/fintech.md` | Payments, lending, financial infrastructure, regtech | Licence ownership, bank-partner dependency, rate-cycle sensitivity |

To add one: copy the fintech annex shape — six dimension notes plus red flags — and keep every instruction anchored to the existing 0–10 scale.
