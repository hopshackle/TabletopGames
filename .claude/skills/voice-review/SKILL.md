---
name: voice-review
description: "Standing final pass on any non-fiction text Claude writes for James: artifacts, web pages, user documentation, READMEs, reports, release notes, emails, slide text. Removes the tells of machine-written prose ('Claudespeak') and moves the text towards James's own voice, using a growing ledger of his old-to-new corrections. Run it automatically before reporting written work as done, and whenever James asks for a 'voice pass', 'voice review', 'style pass', 'de-Claude this', 'make it sound less AI' or 'make it sound like me'. Also use it to log a correction when James rewrites a sentence Claude wrote. Not for fiction or role-playing material: those have their own skills (style-reviewer, review-pass, deep-style-review). Not for code, apart from user-facing documentation."
---

# Voice review

Text Claude writes for James goes through this pass before it is reported as finished. It has two jobs:

1. Remove the habits that mark text as machine-written (`claudespeak-tells.md`).
2. Apply James's recorded preferences (`voice-ledger.md`).

The ledger outranks the tells list. Where they conflict, follow the ledger: it records what James actually chose.

The reviewer recommends and the main agent decides. The reviewer sees only the text and the rules. The main agent knows the audience and purpose, so it can tell a fault from a deliberate choice, such as a term of art or a quotation.

## Step 1: Classify the text

| Kind | Examples | Notes |
|---|---|---|
| **Technical** | user docs, READMEs, API notes, design notes, reports, specifications | Precision outranks style. Never trade an exact term for a plainer synonym. |
| **Public-facing** | web pages, artifact copy, announcements, slide text | Same rules; watch especially for promotional vocabulary. |
| **In James's voice** | emails, posts, letters, anything signed by James | The ledger's voice notes matter most here. First person is fine. |

No flourishes are kept in any kind. Fix every validated finding unless the main agent has a stated reason to keep it (Step 3).

If the project has its own style corpus (for example a `style-examples.md`), read it as well. For that project it outranks this skill's tells list, but not the ledger.

## Step 2: Launch the reviewer

**Standard pass:** one general-purpose subagent (Agent tool).

**Deep pass:** for text over about 3,000 words, or when James asks for a "deep" or "full" review, launch three in parallel, each owning one family from `claudespeak-tells.md`:

| Agent | Family | Sections |
|---|---|---|
| B | Economy | Saying it twice; Stock language and empty framing; Repetition |
| C | Clarity and logic | Encoded wording; Rhetorical shapes; Logic and evidence; Tone |
| E | Mechanics and format | Mechanics; Formatting; Technical text |

Every agent in either pass reads the whole ledger.

Brief (fill in the placeholders):

> You are a copy-editor. **Report only; do not edit any file.**
>
> **Text:** `<absolute path, or the text pasted below>` (review `<the whole text | these sections: …>`).
> **Kind:** `<technical | public-facing | in James's voice>`. **Audience:** `<who reads it>`.
> **Your family:** `<all | B, C or E, with its sections>`. Ignore other families; another agent owns them.
>
> 1. Read `<skill dir>/voice-ledger.md` in full. Any span matching or resembling an "Old" entry is a finding; the matching "New" shows the fix James wants. Cite the entry ID.
> 2. Read `<skill dir>/claudespeak-tells.md` (`<the whole file | your sections>`) and check the text against it.
> 3. Report each finding in this format, in text order:
>    `ID` · `SPAN: "<exact quote>"` · `RULE: <ledger ID or tell name>` · `TYPE: HARD | SOFT` · `FIX: "<full replacement>"` · `WHY: <one line>` · `CONFIDENCE: high | medium | low`
>    HARD means broken: wrong, illogical, ambiguous, an Americanism, or a ledger match. SOFT means a style choice a reasonable editor might defend.
> 4. Finish with at most three overall notes on patterns that repeat across the text.
>
> Be harsh: over-flagging is cheap, because a second reader dismisses false positives. Quote spans exactly; a misquote is discarded. Every fix must itself obey the rules: plain, concrete, said once. "Cut" is a valid fix; say what the sentence reads like afterwards. Never fix a fact by guessing; flag it instead. If the text is clean in your family, say so in one line.

## Step 3: Decide

Merge duplicate findings (keep the better fix), then for each choose **apply**, **adapt** (a better fix of your own) or **keep**.

- **Always fix:** factual or logical errors, ambiguity, Americanisms, ledger matches, anything that obscures meaning.
- **Usually fix:** every other tell. In non-fiction there is no flourish quota.
- **Keep** only for a stated reason: an exact technical term, a quotation, a product or API name, a heading the reader will search for, or a phrase the ledger shows James uses himself.

Apply the changes, then re-read every edited paragraph for knock-on damage: new word echoes, broken rhythm from several adjacent cuts, a pronoun left without its noun, a list whose items no longer match in form.

## Step 4: Grow the ledger

The ledger records **James's** choices, not the reviewer's. Entries come only from James:

- **A direct correction.** James rewrites a sentence Claude wrote, in chat or in the file, or says "change X to Y". Log the original as Old and his version as New.
- **A marked comment.** `{JG: …}` in a document. If it gives the wording, apply it and log it. If it marks a fault without wording (for example `{JG: STYLE}`), offer **exactly 5 numbered rewrites and wait for his pick**; then apply the pick and log it.
- **A stated preference.** A general rule ("never use 'leverage'", "I prefer numerals") goes in the ledger's **Voice notes**, dated, in his words where possible.

When logging:
- Quote Old exactly as Claude wrote it, trimmed to the shortest span that shows the fault. New is James's wording, not a paraphrase, or a rewrite he accepted after flagging the fault (marked as such).
- File it under the closest category, with the next free ID, the date and a short note on the principle.
- If three or more entries share a pattern that the tells list doesn't cover, propose a new tell to James in one line. Add it only when he agrees.

The reviewer's own fixes from Steps 2–3 are **not** logged automatically. If one shows a pattern the ledger lacks, mention it to James as a candidate; log it only if he approves.

If the skill directory is read-only, put the proposed entries in the reply instead and say so.

## Step 5: Report

One line to James: that the voice review ran, how many changes were made, and anything kept on purpose with its reason (for example "kept 'idempotent': the term is exact"). Add any ledger candidates in a second line. Don't list routine fixes.
