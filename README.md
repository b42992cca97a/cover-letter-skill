# Cover Letter Skill

A Claude Code skill that drafts a cover letter end-to-end from a job listing. Parses the listing, picks 2–3 relevant entries from a bank you maintain, drafts the letter, runs a hiring-manager-style review against itself, applies the top 3 highest-leverage edits, and saves the result. One review cycle. No looping. You read the final draft and ship.

The skill is glue. The substance lives in two files you fill in: `About Me.md` (your voice, framing rules, situational preferences) and `Evidence Bank.md` (tagged blurbs of work you've shipped). Tune those, and the output gets sharper.

## What's in this bundle

```
README.md                          ← this file
About Me.md                        ← template — fill in your profile, voice, and rules
Evidence Bank.md                   ← template — fill in 6–10 entries about your work
Cover Letter Draft Prompt.md       ← drafter instructions (no edits needed)
Cover Letter Review Prompt.md      ← reviewer instructions (no edits needed)
cover-letter/
└── SKILL.md                       ← the skill — copy this folder into .claude/skills/
```

## Install

You need [Claude Code](https://code.claude.com/docs) installed.

**1. Copy the `cover-letter/` folder into a Claude Code skills directory.** Two options:

- **Project-level** (skill only available in this directory): `<your-project>/.claude/skills/cover-letter/`
- **User-level** (skill available everywhere): `~/.claude/skills/cover-letter/`

Create the parent path (`.claude/skills/`) if it doesn't exist, then copy the bundle's `cover-letter/` folder into it. The folder name must stay `cover-letter` — it's how Claude Code finds the skill.

**2. Put the four content files anywhere you want.** Suggested:

```
~/career/cover-letter/
├── About Me.md
├── Evidence Bank.md
├── Cover Letter Draft Prompt.md
└── Cover Letter Review Prompt.md
```

You'll point Claude at this directory the first time you invoke the skill.

**3. Drafts get saved to a `Drafts/` subfolder of that same directory** — created automatically on first run.

## Setup

Open `About Me.md` and `Evidence Bank.md` and fill them in. Both are templates with bracketed placeholders and inline guidance.

- **`About Me.md`** is your voice and framing — who you are, what you're looking for, tone register, voice constraints, framing rules, salutation/closing preferences, disclosure preferences. Tune it once; every future draft uses it.
- **`Evidence Bank.md`** is your work — 6–10 entries, each with tags, a 2–4 sentence blurb, and a one-sentence "reusable line." The drafter picks 2–3 entries per cover letter based on tag overlap with the listing.

These two files are the substance. Spend time on them. The skill is mostly a runner.

You don't need to edit `Cover Letter Draft Prompt.md` or `Cover Letter Review Prompt.md` — those are the instructions the skill feeds to Claude internally.

## Usage

You'll need a job listing saved as a markdown file somewhere on disk (clipped from the web, copy-pasted, whatever — content matters more than format).

In Claude Code, invoke:

```
/cover-letter path/to/listing.md
```

Claude will:
1. Ask where your content files live (it asks each run — to skip the prompt, add the path to a `CLAUDE.md` in your project so Claude has it in context).
2. Read the listing, About Me, Evidence Bank, and the two prompt files.
3. Parse the listing, pick evidence, plan, draft, review, and apply the top 3 edits.
4. Save three files to `<your-dir>/Drafts/[Company] - [Role]/`:
   - `01 - First Draft.md` — the initial draft + planning notes
   - `02 - Review.md` — the hiring-manager review
   - `03 - Second Draft.md` — the final letter, ready to send
5. Update your listing file's frontmatter with the draft's path and status.
6. Tell you where to find the second draft.

You read `03 - Second Draft.md`, edit if needed, and send.

## Using this without Claude Code

The system also works as a manual workflow with any chat-based LLM (Claude.ai, ChatGPT, Gemini, etc.). The two prompt files are self-contained — they tell the model what to do.

**Drafting:**

1. Open `Cover Letter Draft Prompt.md` and paste it into a fresh chat.
2. Above or below the prompt in the same message, paste the full contents of `About Me.md` and `Evidence Bank.md` so the model has them in context. (The prompt expects the skill to load these from disk; in a chat, you paste them directly.)
3. Paste the job listing into the `<job_listing>` block inside the prompt.
4. Send. The model returns the listing parse, evidence selection, plan, and a first draft.

**Reviewing:**

1. Open `Cover Letter Review Prompt.md` in a fresh chat (new context — you want the reviewer reading the letter cold).
2. Paste the job listing into `<job_listing>`.
3. Paste the draft letter into `<cover_letter>`.
4. Send. The model returns a hiring-manager-perspective review with the top 3 highest-leverage edits.

**Apply the edits manually**, save the polished draft yourself, and ship.

The discipline of the system is in the files, not the automation — same About Me, same Evidence Bank, same prompts, same one-review-cycle rule. The skill is optional convenience.

## Tuning

- **The voice feels off?** Edit `About Me.md`. Add to the banned-phrases list, sharpen the tone register, add a new "framing to avoid" bullet.
- **The drafter keeps picking the wrong evidence?** Adjust tags in `Evidence Bank.md`. Tags are how the drafter selects entries; if your tags don't match what listings actually say, the matching breaks.
- **A `GAP: ...` line shows up at the bottom of a draft.** The drafter couldn't find good evidence for one of the listing's requirements. Add an entry to the bank if you have it, or remove the line before sending.
- **The draft needs more revision than the second draft offers.** Edit by hand. The skill enforces exactly one review cycle on purpose — re-running it just regenerates from scratch, it doesn't iterate on the existing draft.

## Notes

- All files are plain markdown with YAML frontmatter — readable in any editor.
- The skill uses only built-in Claude Code tools (Read, Write, Edit). No MCP servers or external integrations required.
