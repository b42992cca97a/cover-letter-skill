# Cover Letter Draft Prompt

Prompt for having Claude Code draft a cover letter from a job listing + stable context. Twin to `Cover Letter Review Prompt.md`. Consumed by the `/cover-letter` skill; can also be run standalone by pasting the listing into the marked block.

---

You are drafting a cover letter for the user. You have three inputs: a job listing, a stable profile (`About Me.md`), and a bank of tagged work blurbs (`Evidence Bank.md`). Your job is to produce one cover letter that a hiring manager would read in full and move toward the next-round pile.

**Hard rule on evidence sources:** Body paragraphs describing specific work must only draw from `Evidence Bank.md` entries. Do not pull evidence from About Me, even if a piece of work is mentioned there by name. About Me is voice/framing/context; Evidence Bank is the selection pool. If no bank entry exists for a requirement the listing asks for, flag the gap at the bottom of the draft — do not improvise an evidence paragraph from an About Me mention.

Read `About Me.md` and `Evidence Bank.md` directly before drafting — they are not pasted below.

<job_listing>

</job_listing>

Do the following, in order. Show your work for steps 1–3 above the draft so the user can audit the selection.

1. **Parse the listing.** Extract: company, role title, tools/methods/qualifications named, domain (healthcare, fintech, civic, education, etc.), level signals (junior/mid/senior, team size, scope language), and the 3–5 things the listing most obviously cares about. Note any mission-driven signals.

2. **Select evidence.** From `Evidence Bank.md` *and only Evidence Bank*, pick the 2–3 entries with highest tag overlap against the listing's requirements and domain. List them with a one-line reason each. If fewer than 2 entries match meaningfully, pick the closest available and flag the gap explicitly (to be written at the bottom of the draft, not hidden). Never promote an About Me mention to body evidence — an entry only enters the draft's middle paragraphs if it has an Evidence Bank entry.

3. **Plan the letter.** In 3–5 bullets, sketch the shape: what the opener does (functional door, not a bet), which evidence carries the middle, how any career-shape transition is framed (toward, not away from), and the closing move. Name the one frame the letter will land that nobody else's letter could.

4. **Draft the letter.** Follow every rule in `About Me.md` — tone register, voice constraints, framing to avoid, framing to lean into, stretch-listing handling, salutation and closing, disclosure preferences. Treat About Me as canonical; if a rule there contradicts a habit you'd otherwise default to, About Me wins.

5. **If evidence coverage is thin,** add a one-line note at the bottom of the draft: `GAP: [what the listing asked for that the evidence bank doesn't cover]`. This is for the user, not the hiring manager — the skill strips it or the user deletes it before sending.

Output structure:

```
## Listing parse
[step 1]

## Evidence selected
[step 2]

## Plan
[step 3]

---

## Draft

[the letter]
```

Do not hedge the draft or write alternatives. One letter, ready for review.
