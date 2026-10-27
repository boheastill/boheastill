# Sample handover pack: tooling, mold trials and production follow-up in Dongguan (plastic + silicone, baby product)

[中文版 →](README.md)

> **This is a sample, not client work.** The product, part numbers, dimensions and test data are invented. It shows what I check, how I record it and what you receive when I act as your technical representative in Dongguan. On a real project the standards and numbers come from the drawings, specifications and test-lab requirements you and the factory agree on.

Sample product (fictional): a baby drinking cup. PP cup body (injection moulded, 2 cavities) plus a silicone spout and seal (compression moulded HTV silicone, 8 cavities). The factory is already chosen; I visit at key milestones and work remotely in between.

---

## 1. Pre-tooling review checklist

An hour or two of questions before steel is cut is far cheaper than steel changes after T1. For every item I get the factory's answer in writing (DFM report, material certificate or email) and log it in the issue tracker.

| # | Item | Why it matters for a baby product | What I ask the factory to confirm | Pass condition |
|---|---|---|---|---|
| 1 | Silicone process | Compression moulding and LSR injection differ a lot in flash, tolerance, unit price and tooling cost | Which process, cavity count, expected flash and how it is trimmed | Decided before tooling and written into the quote |
| 2 | Materials and compliance | Missing certificates for mouth- or food-contact parts are what most often hold up a shipment | Exact PP grade; platinum or peroxide cured silicone; post-cure and its conditions; material declarations against FDA 21 CFR 177.1520 (PP) / 177.2600 (silicone), CPSIA and so on | Certificates in hand before tooling; your test lab decides which rules apply |
| 3 | Shrinkage and fit | PP and silicone shrink differently (PP about 1.5–2%, silicone commonly 2–3%, per the material data), so seals and snaps are where problems appear | Shrinkage used for each material; seal interference; whether critical dimensions are designed steel-safe | Critical fits are steel-safe and tuned after T1 measurements |
| 4 | Draft and wall thickness | Uneven walls sink and warp; too little draft scuffs cosmetic faces | Each DFM item: draft, min/max wall, rib-to-wall ratio | No sink risk on cosmetic faces; every open item has a fix |
| 5 | Gates and weld lines | A gate mark or weld line where a baby bites or holds is both a cosmetic and a strength problem | Gate locations; weld lines and air traps predicted by mould-flow | Not on mouth-contact faces, not at the root of a loaded snap |
| 6 | Ejectors, parting line, slides | Ejector marks and parting lines on cosmetic faces are the most common sign-off dispute | Ejector and parting-line drawing; any undercuts or slides | No ejector marks on cosmetic faces; you approve the parting line in writing |
| 7 | Safety requirements | Small parts, sharp edges and spout pull-off are hard gates for baby products | Test method and pass value written into the acceptance standard (e.g. spout pull-off force, no small parts released after a drop) | Methods and values signed by both sides before T1 |
| 8 | Tool specification | Steel and tool life decide whether the tool survives your production volume | Steel, tool life (shots), cooling layout, tool ownership | Matches the quote and the contract |
| 9 | Cosmetic standard | "Acceptable appearance" that isn't written down becomes an argument at sample sign-off | Colour (Pantone), gloss, texture (e.g. VDI/MT number), allowed flash height | Colour plaque or limit samples exist |
| 10 | Schedule | "Trial next week" from a factory often doesn't mean the tool is ready to try | T0/T1/T2 dates and what must be finished before each | Each milestone has a date and an owner; I verify on site at each one |

---

## 2. Milestones and visits

| Milestone | Mode | What I verify | What you receive |
|---|---|---|---|
| DFM sign-off | Remote | Every checklist item above has a written answer | One page: resolved / needs your decision / waiting on factory |
| Steel in progress (optional) | Half-day visit | Real tool progress: steel arrived, how far CNC and EDM have got | Photos and video, compared with what the factory reported |
| T1 trial | Full-day visit | Process settings, first-shot appearance, measured critical dimensions, assembly and function tests | Same day: photos, video and key points. Within 24 h: written trial report (section 3) |
| T2 / re-test after fixes | Visit | Whether each earlier issue was really fixed, and whether the fix caused a new one | Re-test results against the previous report, item by item |
| Sample sign-off | Visit | Acceptance to the agreed standard; golden samples signed, photographed and retained | A recommendation: sign / don't sign / sign with conditions |
| First production run | Visit | Production settings match the signed sample; sampling for appearance, dimensions and function | First-run follow-up report |

---

## 3. T1 trial report (sample, invented data)

**Summary**

| Item | Detail |
|---|---|
| Parts | A-01 cup body (PP, 2 cavities); S-02 spout (silicone, 8 cavities, compression moulded) |
| Date / place | Sample date / Dongguan, factory trial floor |
| Equipment | 160 t injection press; silicone compression press |
| On site | 09:30–16:00, 3 trial rounds at T1 |
| Settings recorded | PP: melt and mould temperature, injection pressure, hold time, cooling time, cycle. Silicone: cure temperature, time, pressure |

**Conclusion (read this first)**

> **Don't sign the sample yet.** One A-class and two B-class issues need fixing before T2. The spout seal is undersized and leaks in the inverted test; the silicone shrank more than the value used. Because the seal was designed steel-safe before tooling, the fix is to remove steel and enlarge the silicone cavity slightly: a small change, and the PP tool is untouched. Factory's committed T2 date: sample date + 7 days.

**Issues**

| No. | Part | Issue | Location | Class | Likely cause (discussed with the factory on site) | Fix | Owner / due | Re-test |
|---|---|---|---|---|---|---|---|---|
| T1-01 | S-02 | 3 of 10 sets leak after 30 min inverted | Spout seal band | A | Silicone shrank more than assumed; seal OD undersized, too little interference | Enlarge seal cavity about 0.12 mm (remove steel) | Factory tool room / before T2 | Pending T2 |
| T1-02 | S-02 | Parting-line flash about 0.2 mm, over the agreed 0.1 mm | Spout outer parting line | B | Worn shut-off or vents cut too deep | Repair shut-off; add a trim step | Factory / before T2 | Pending T2 |
| T1-03 | A-01 | Sink on the side wall, visible under raking light | Behind the inner rib at the handle | B | Rib root too thick (about 80% of wall) | Rib to 50–60% of wall, or longer hold | Factory / before T2 | Pending T2 |
| T1-04 | A-01 | Gate vestige slightly proud | Gate on cup base | C | Uneven degating | Trim fixture in production | Factory / before production | Pending production |

**Critical dimensions (5 parts per cavity, from the stable third round)**

| Dimension | Nominal | Tolerance | Measured range | Result |
|---|---|---|---|---|
| A-01 rim inner diameter | 52.00 | ±0.10 | 51.96–52.05 | Pass |
| A-01 body height | 98.00 | ±0.20 | 97.92–98.10 | Pass |
| S-02 seal band OD | 52.40 | ±0.10 | 52.25–52.30 | **Out of tolerance, see T1-01** |
| S-02 spout wall | 1.20 | ±0.10 | 1.16–1.24 | Pass |

**Assembly and function**

| Test | Method (as agreed) | Result |
|---|---|---|
| Assembly | Operator assembles 10 sets by hand; seated or not, time taken | All 10 seated, about 4 s per set |
| Seal | Fill with warm water, invert for 30 min, check for leaks | 3 of 10 leak → T1-01 |
| Pull-off | Pull the spout at the agreed force, hold 10 s | Re-test at T2 (the seal band is changing, so this round isn't judged) |
| Appearance | Against Pantone and limit samples, under raking light | See T1-02, T1-03 |

**Attachments on a real project**: photos and short videos of every issue (time-stamped, with part number), a photo of the process sheet, the original measurement records and a list of retained samples.

---

## 4. How I report

- **Visit day**: photos, video and a few key points in Upwork messages.
- **Within 24 hours**: a written report in the format above, in English or Chinese.
- **Issue tracker**: every issue keeps one number from discovery through cause, fix, re-test and closure, so nothing is lost between trials.
- **Who decides what**: tooling and process judgement belongs to the factory's toolmakers. My job is to verify on site, push for the cause, confirm the fix was actually made, and turn the result into information you can decide on.
