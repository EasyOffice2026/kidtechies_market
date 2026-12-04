---
file: content-queue.md
owner: Founder (sets priority) / Content Factory (marks consumed)
version: 0.1-DRAFT
last-approved: NOT YET APPROVED
---

# Content queue

The Content Factory takes the **topmost item with status `READY`**, writes its
package, then marks it `DONE` with the draft folder date. It never picks a
`BLOCKED`, `DONE` or `HOLD` item, and never invents a topic that is not on this
list.

This is a governed file. It decides what gets written, so it carries the same
owner/version discipline as the five knowledge files, even though KT/DEV/2026-001
lists only five. (Analysis finding F5.)

## Status values

`READY` - may be written now.
`BLOCKED` - depends on something unresolved; the reason is in the Notes column.
`DONE` - written; draft folder recorded.
`HOLD` - deliberately parked by the founder.

## Queue

| # | Item | Source | Persona | Status | Notes |
|---|---|---|---|---|---|
| 1 | **Your child's school starts teaching AI this term — what they'll learn, and what you can do at home** | Dossier S05 channel #1, re-angled | Vision 2030 parent | **DONE** | Written 2026-09-18 → `drafts/2026-09-18/`. **Regenerated 2026-10-17 → `drafts/2026-10-17/`** after the privacy correction; social, email and video hook unchanged. UAE-first per D5; Saudi used as context only. Article, 5 captions, nurture email, video hook, self-check. Now evergreen parent help, not news — the September window has closed (`ops/gtm-plan.md`). Arabic waits for a native reviewer (D6); the market is worldwide (D12). Nothing is posted before D1. |
| 1b | AI sounds certain even when it's wrong — how to teach a nine-year-old to notice | Agent 1 briefing, 2026-09-18 | Worried screen-time parent | **DONE** | Written 2026-11-16 → `drafts/2026-11-16/` on the client's account — the first Content Factory run there. The most-cited parent anxiety answered by the product's founding premise. Overlaps with the site's own welcome email 3 (sent on day 4, "Three things AI gets wrong"), which is product copy, not this package — the package's own nurture email must not copy it. |
| 1c | What does an AI course for children actually cost? A plain comparison | Agent 1 briefing, 2026-09-18 | Both parent personas | HOLD | The price decision is made (D8, 2026-10-18): $70 instead of $100, one payment; no "months of the alternatives" multiple. A comparison with **named** competitors at dated, sourced prices is allowed. Stays on HOLD until the approver releases it. Every competitor price must be re-verified on the vendor's own pricing page before writing — the table in `product-facts.md` is indicative only. |
| 2 | The lantern that learned the way | Story Shelf | Vision 2030 parent | READY | Story Shelf SEO layer: the story, the AI idea inside it, a discussion question. The tales have no printable sheet — do not promise one. The one call to action is the free first mission. Link the tale once, in the article only: https://www.kidtechies.com/stories/the-lantern-that-learned-the-way (a reading link, not a call to action; the free first mission stays the one call to action). |
| 3 | The mirror that only knew roses | Story Shelf | Worried screen-time parent | READY | The AI idea here is training-data bias. Strong fit for the safety persona. Link the tale once, in the article only: https://www.kidtechies.com/stories/the-mirror-that-only-knew-roses (a reading link, not a call to action; the free first mission stays the one call to action). |
| 4 | The clockwork nightingale | Story Shelf | Vision 2030 parent | READY | Link the tale once, in the article only: https://www.kidtechies.com/stories/the-clockwork-nightingale (a reading link, not a call to action; the free first mission stays the one call to action). |
| 5 | The baker who sorted the starfruit | Story Shelf | Vision 2030 parent | READY | Unblocked 2026-09-18 from the live sitemap. Link the tale once, in the article only: https://www.kidtechies.com/stories/the-baker-who-sorted-the-starfruit (a reading link, not a call to action; the free first mission stays the one call to action). |
| 6 | Wren and the whispering wood | Story Shelf | Worried screen-time parent | READY | Unblocked 2026-09-18 from the live sitemap. Link the tale once, in the article only: https://www.kidtechies.com/stories/wren-and-the-whispering-wood (a reading link, not a call to action; the free first mission stays the one call to action). |
| 7 | The two guardians of the amber bridge | Story Shelf | Vision 2030 parent | READY | Unblocked 2026-09-18 from the live sitemap. Link the tale once, in the article only: https://www.kidtechies.com/stories/the-two-guardians-of-the-amber-bridge (a reading link, not a call to action; the free first mission stays the one call to action). |
| 8 | How to explain AI to a 7 year old | Dossier S05 channel #2 | Vision 2030 parent | READY | Answer-first article targeting a real parent query. The courses are designed for 9-12 and adaptable for 6-8 — say so; never present them as built for a 7-year-old (`product-facts.md`, age range). |
| 9 | Is ChatGPT safe for kids | Dossier S05 channel #2 | Worried screen-time parent | READY | Highest-intent query on the list. Calm voice, no fear. |
| 10 | What should a 10 year old know about AI | Dossier S05 channel #2 | Vision 2030 parent | READY | |
| 11 | AI curriculum in Saudi schools - what parents are asking | Dossier S05 channel #2 | Vision 2030 parent | READY | Every ministry claim needs a primary dated source. See `claims-allowed.md`. |
| 12 | Three things AI gets wrong that your child should be able to spot | Dossier S04 nurture Day 4 | Both parent personas | READY | Same topic as the site's own welcome email 3 (day 4), which is product copy: write a fuller article, do not copy the email. Pure value, no pitch. |
| 13 | What to say when your child asks whether AI is alive | Dossier S04 nurture Day 10 | Both parent personas | READY | Parent-only guide. Same topic as the site's welcome email 5 (day 10); do not copy it, and do not claim how soon children ask — there is no source. |
| 14 | Running a 40-minute AI club with no devices for half the room | Dossier S03 multiplier | Teacher / homeschool lead | READY | The teacher persona's literal question. Pairs with the school page. |
| 15 | AI Detective Academy - Mission 1 walkthrough for parents | Mission | Vision 2030 parent | READY | Free-mission CTA lands naturally here. |

## Founder instructions

- Reorder freely. The Factory always takes the top `READY` item.
- Items 5-7 unblocked on 2026-09-18 — all six Story Shelf titles were recovered
  from the live sitemap, so the full SEO layer is now writable.
- Item 14 (the teacher/club article) leans on printable sheets. They exist —
  one per mission, verified 2026-10-07 (D10). Keep the teacher caveat: a
  teacher is still reviewing the quiz wording (`product-facts.md`).
- Keep at least three `READY` items above any `BLOCKED` one so a Monday,
  Wednesday or Saturday run never stalls.
