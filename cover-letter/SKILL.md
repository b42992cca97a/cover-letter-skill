---
name: cover-letter
description: Draft a cover letter end-to-end for a given job listing file. Parses the listing, selects evidence, drafts, self-reviews, applies high-leverage edits, and saves all artifacts. Use when the user invokes /cover-letter with a path to a listing file.
allowed-tools: Read, Write, Edit
---

# Cover Letter

Automates cover letter drafting end-to-end so the user only engages at final polish.

## Environment & tools

This skill reads and writes plain markdown files on disk. Use:

- **Read** for all file reads (listing, About Me, Evidence Bank, prompts, draft files)
- **Write** for creating new artifacts (First Draft, Review, Second Draft)
- **Edit** for targeted updates to existing files (e.g., the listing file's frontmatter)

No MCP server or external integration is required. Files are markdown with YAML frontmatter; the skill treats them as text.

Whenever a frontmatter block in this skill shows `YYYY-MM-DD`, fill in today's actual date.

## Invocation

```
/cover-letter [path-to-listing-file]
```

The argument is a path to a markdown file containing the clipped listing. If no argument is given, ask the user for the listing path before proceeding.

## Required files

First, ask the user for the working directory if they haven't told you. Then read these four files at its top level (plus the listing) before taking any other action:

1. `About Me.md` — stable profile, voice constraints, framing rules
2. `Evidence Bank.md` — tagged project blurbs
3. `Cover Letter Draft Prompt.md` — drafter instructions
4. `Cover Letter Review Prompt.md` — reviewer instructions

Drafts are written to a `Drafts/` subfolder of that same directory.

## Pipeline

Run these steps in a single invocation. Do not stop for user input between steps — the user reviews at the end.

### 1. Parse the listing
Extract: company, role title, stack/tools named, domain, level signals, and the 3–5 things the listing most obviously cares about. Note mission-driven signals.

### 2. Select evidence
From Evidence Bank, pick the 2–3 entries with highest tag overlap against the listing's stack and domain. If fewer than 2 match meaningfully, use the closest and flag the gap (written at the bottom of the draft as `GAP: ...`).

### 3. Produce the First Draft
Apply the Cover Letter Draft Prompt using About Me + Evidence Bank + the parsed listing. Substitute the listing content into the prompt's `<job_listing>` block. End the letter with a signature block sourced from About Me.md (name + contact). Output structure per that prompt: `## Listing parse`, `## Evidence selected`, `## Plan`, `---`, `## Draft`.

Save to: `<dir>/Drafts/[Company] - [Role]/01 - First Draft.md`

Where `<dir>` is the working directory the user pointed you at. Create the `Drafts/` subfolder if missing.

Frontmatter:
```yaml
---
created: YYYY-MM-DD
tags: [career, cover-letter, draft, first-draft]
company: "<Company>"
role: "<Role>"
listing: "<path-to-listing-file>"
stage: first-draft
---
```

Use the path the user passed in (relative or absolute, whichever they gave you).

### 4. Produce the Review
Apply the Cover Letter Review Prompt to the First Draft's `## Draft` section (not the planning sections). Substitute the JD into `<job_listing>` and the draft letter into `<cover_letter>`. Save the full review output (sections 1–6) as the body of the file.

Save to: `<dir>/Drafts/[Company] - [Role]/02 - Review.md`

Frontmatter:
```yaml
---
created: YYYY-MM-DD
tags: [career, cover-letter, review]
company: "<Company>"
role: "<Role>"
reviews: "01 - First Draft.md"
stage: review
---
```

### 5. Produce the Second Draft
Apply the **top 3 highest-leverage edits** from the review (section 6 of the Review Prompt output). Ignore nits. Do not run another review cycle — exactly one review, by design.

Save to: `<dir>/Drafts/[Company] - [Role]/03 - Second Draft.md`

Frontmatter:
```yaml
---
created: YYYY-MM-DD
tags: [career, cover-letter, draft, second-draft, ready-to-send]
company: "<Company>"
role: "<Role>"
listing: "<path-to-listing-file>"
based-on: "01 - First Draft.md"
review: "02 - Review.md"
stage: ready-to-send
---
```

The Second Draft file contains **only the letter text** — no planning sections, no review summary. This is what the user reads.

### 6. Update the listing file's frontmatter
On the listing file, update or add these fields:
- `status: ready-to-send`
- `draft-created: YYYY-MM-DD`
- `draft: "<absolute-path-to-03-Second-Draft.md>"` (use the absolute path — the listing may live far from the working directory)

If the file already has a frontmatter block, edit those fields in place. If it doesn't, prepend a new YAML block at the top.

### 7. Final message to the user
Keep it short. Template:

> Draft ready: `<dir>/Drafts/[Company] - [Role]/03 - Second Draft.md`
>
> Evidence used: [entry 1], [entry 2], [entry 3]
> [If gap flagged: `GAP: ...`]
>
> Review → edit → submit. Do not re-run the skill to polish — edit manually or re-run fresh.

## Hard rules

- **Exactly one review cycle.** If the Second Draft needs more work, the user edits by hand or re-runs the skill from scratch. Never loop.
- **Voice constraints live in About Me.md.** Do not inline voice rules into this skill. If the user wants voice changes, they edit About Me.
- **First Draft is saved but not surfaced.** The user reads the Second Draft only.
- **No placeholder text in the Second Draft.** No `[your name]`, no `[company]`. The draft must be send-ready.
- **Signature block:** Pull from About Me.md (name + contact). Do not hard-code in this skill.
- **GAP line:** If evidence coverage was thin, include `GAP: ...` at the very bottom of the Second Draft (below signature, visually separated). The user removes it before sending.

## Folder handling

If `<dir>/Drafts/[Company] - [Role]/` already exists (re-run for the same role), append a suffix: `[Company] - [Role] (2)`, `(3)`, etc. Do not overwrite prior drafts. The `based-on` / `review` paths in frontmatter are bare filenames within the same folder, so they resolve correctly even when suffixed.

## Error cases

- **Listing file doesn't exist:** stop and tell the user; don't guess the path.
- **About Me or Evidence Bank missing:** stop and tell the user; the skill is glue, those files are the substance.
- **Evidence Bank has zero matching tags:** still produce a draft, but the `GAP` line should name what was asked for and what's available.
