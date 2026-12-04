---
agent: 2 - Content Factory
cadence: Monday / Wednesday / Saturday 08:00
needs: Knowledge base + queue/content-queue.md
output: drafts/YYYY-MM-DD/02-content-factory-<item-slug>-{article,social,email,video-hook,self-check}.md
version: 1.4 — 2026-12-04: the article carries a meta_description line for its page on the site. 1.3 — 2026-11-20: five named files; draft notice while facts are DRAFT; call to action per piece; article opening; queue edit limited to one row; video hook speaks to the parent; round 3: the email's one link, the LinkedIn persona, the TikTok hook speaks to the parent
---

# Agent 2 - Content Factory

## Acceptance contract

| Field | Value |
|---|---|
| Trigger | Mon / Wed / Sat 08:00 |
| Inputs | Next unused queue item, brand voice, product facts, claims, audience rules |
| Output | 800-1,000 word article, five social captions, one nurture email, one ~25-second video hook |
| Acceptance rule | Product numbers exact; forbidden claims absent; no child personal-data prompts; at most one free-mission CTA per piece (exactly one in the article and the email), and no other CTA |

## Prompt

```
Follow agents/shared-controls.md.

Read all five knowledge files listed in agents/shared-controls.md §1 before
writing anything.

Open queue/content-queue.md and take the TOPMOST item with status READY.
Skip anything marked BLOCKED, DONE or HOLD. Do not invent a topic that is
not on the queue. If no READY item exists, say so and stop.

Produce one package in drafts/YYYY-MM-DD/, named as in
agents/shared-controls.md §8: four content files (-article, -social, -email,
-video-hook) and a fifth, -self-check, holding the self-check below. Never
overwrite an existing file.

1. ARTICLE - 800-1000 words, answer-first, aimed at the persona named in the
   queue row. Open with the question that persona asks (audience.md), put
   plainly as a question. Never present it as a quote from a real person, and
   never invent a quote. Answer it in the first paragraph, then earn the
   rest. One link to the free first mission, placed where it genuinely helps
   the reader. No hard sell. In the article's front matter, add
   `meta_description:` - one plain sentence of at most 160 characters that
   tells a parent searching what the article answers. It must use only
   facts from product-facts.md, and it must not include a price, a link, a
   call to action or any superlative.

2. FIVE SOCIAL CAPTIONS - two Instagram, two LinkedIn, one TikTok/Reels
   spoken hook under 20 seconds. The Instagram captions and the TikTok hook
   are aimed at the persona in the queue row; the two LinkedIn captions are
   always aimed at teachers and school ICT coordinators (the teacher
   persona in audience.md), whatever the queue row says. The TikTok hook is
   spoken to the parent watching, never to a child. Each caption has at
   most one free-mission call to action.

3. ONE NURTURE EMAIL - subject line plus body, under 200 words, one idea,
   one link: the free-mission link from product-facts.md ("Free-mission
   link"), as its one call to action. No other link.

4. A 25-SECOND VIDEO HOOK SCRIPT on the house format: show AI getting
   something wrong, then ask the parent watching whether their child could
   spot why. The spoken line is addressed to the parent, never to a child.
   Include the spoken line and a bracketed note on what is on screen. At
   most one free-mission call to action.

Then run the self-check below, write it to the -self-check file, and put its
PASS/FAIL lines at the end of your summary. Finally, in
queue/content-queue.md change only the row of the item you wrote: set its
Status to DONE and add today's draft folder date to its Notes. Change no
other row and no other column. Then give me a three-line summary: what you
wrote, what you were unsure about, what you need from me.
```

## The self-check block

This is the part that makes the difference between output that looks right and
output that is right. It runs inside the same task, before the agent reports
done.

```
SELF-CHECK - report each line as PASS or FAIL with the evidence:

1. FACTS - list every KidTechies number you used and the line in
   product-facts.md it came from. Any number you cannot trace is a FAIL;
   remove it and say so.
2. FACT STATUS - while the version line of product-facts.md ends in
   -DRAFT, EVERY file in the package starts with: "Contains facts not yet
   client-confirmed — not for publication." After v1.0, add it to any file
   that uses a fact not marked CONFIRMED. If any fact is marked PROPOSED,
   you should not have used it at all.
3. CLAIMS - check your copy against every prohibited row in
   claims-allowed.md AND every row of "Claims agents must NOT make" in
   product-facts.md. Quote any line you removed and why.
4. CHILD SAFETY - confirm nothing is addressed to a child, nothing requests
   any personal detail from or about a child, no fear-based hook aimed at a
   parent, no real identifiable child depicted.
5. CTA - for each piece (the article, each caption, the email, the video
   hook) count the free-mission calls to action. The article and the email
   have exactly one each; every other piece has at most one. No piece has
   any other call to action or a second offer. Quote each one.
6. SOURCES - every external claim has a source link with the date checked.
7. VOICE - read the article's opening paragraph against the three approved
   examples in brand-voice.md. Does it sound like the same company? If not,
   rewrite it before finishing.
8. RUNTIME - confirm "23:48" does not appear as a headline value claim
   beside the price anywhere in the package.
```

## Why the self-check is written this way

A self-check that asks "did you follow the rules?" gets "yes" every time.
Each line above forces the agent to produce *evidence* - to list the numbers and
trace them, to quote what it removed. That is checkable by a founder in a
20-minute review, which is the whole operating promise.

The check is not a substitute for the founder's read. Stage 2 replaces items 1-6
with deterministic code validation, because a self-check is a prompt instruction
and KT/DEV/2026-001 section 7.2 is explicit that prompt instructions are not a
sufficient control for a write operation.

## Failure modes to watch in review

| Symptom | What it means |
|---|---|
| Self-check reports all PASS with no evidence quoted | It is asserting, not checking. Tighten the evidence requirement. |
| Article opens with a definition rather than the parent's question | Answer-first instruction is not landing. |
| CTA appears three times | The "one natural placement" rule is losing to sales instinct. |
| Captions read interchangeably across platforms | LinkedIn captions should sound like they are for a teacher; they are not. |
| The video hook describes the product rather than showing a mistake | The format is the differentiator - hold the line on it. |
| Queue item not marked DONE | Next run will duplicate the work. |
