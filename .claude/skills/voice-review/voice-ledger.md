# Voice ledger

James's recorded preferences. Every review reads this file in full, and it outranks `claudespeak-tells.md`.

Entries come only from James: his corrections of text Claude wrote, his `{JG: …}` comments, and rules he has stated. The reviewer's own fixes are never added without his approval. See SKILL.md, Step 4.

## How to add an entry

- **Old:** Claude's text, quoted exactly, trimmed to the shortest span that shows the fault.
- **New:** James's replacement, verbatim. Write *(cut)* if he deleted it. If he flagged the fault and accepted a rewrite, give the rewrite and mark the note "rewrite accepted". If he gave an instruction rather than wording, put it in italics.
- **Note:** the principle, in a few words, then the date and source (e.g. `README edit, 11 Dec 2026`).
- IDs run on across the whole file (V for voice notes, L for ledger pairs) and are never reused. If an entry is withdrawn, strike it through rather than deleting it.
- Escape a literal `|` inside a quote as `\|`.

---

## Voice notes

General rules James has stated. Quote him where possible.

| ID | Rule | Source |
|---|---|---|
| V1 | Brevity over prolixity. Keep to the main point. | Standing preference |
| V2 | Avoid clichéd language. | Standing preference |
| V3 | Don't end with follow-on questions or offers unless asked. | Standing preference |
| V4 | British spelling and idiom throughout. | Style corpus (Americanisms are always fixed) |
| V5 | Numerals, not words, for quantities and counts. | Style corpus |
| V6 | Cut tails that say again what the sentence has shown: "utterly redundant, and way too commonly used". | James, 2 Oct 2026 |
| V7 | Bold is for names and key decisions, not emphasis. | Style corpus |
| V8 | Say less. Reduce the amount of information; when in doubt, cut. "You have a default tendency to sesquipedality and additional analyses." | Report review, 22 Nov 2026 |
| V9 | Don't describe in prose what a table or figure already shows: "let the data in the table speak for itself". A number the table doesn't hold may go in the prose. | Report review, 22 Nov 2026 |
| V10 | Never point back ("the test above", "as shown above"). Name the thing. | Report review, 22 Nov 2026 |
| V11 | Captions are plain sentences about the results. No "Label: noun-stack" captions, no speculation on next steps. | Report reviews, 25 Oct and 6 Nov 2026 |
| V12 | Give things reader-facing names that say what they contain, not internal or run names. | Report review, 22 Nov 2026 |
| V13 | No significance thresholds and no "significant": "any suggestion that p = 0.05 is some critical boundary is anathema. Just report the p-values." | Report review, 30 Oct 2026 |

---

## Ledger pairs

Grouped by the categories in `claudespeak-tells.md`. Add a new category heading only when no existing one fits.

### Saying it twice

| ID | Old | New | Note |
|---|---|---|---|
| L1 | "With Random for all players, each Go Fish player wins 36 ± 1.2% and each Scopa player 57 ± 1.1%" | *(cut)* | Prose repeating the table: "It is obvious from the data; you are just repeating yourself." Report comment, 22 Nov 2026 |
| L2 | "Win rates are 0.72–0.85, against 0.27–0.51 …" | *(cut)* | Second finding restating the first: "The first one says all that needs to be said." Report comment, 25 Oct 2026 |
| L3 | "Search took 23–71 ms per decision on the cluster." | *(cut)* | Caption repeating its figure: "Yes - we can see." Report comment, 25 Oct 2026 |
| L4 | "Seats are 1-based, matching the Valet format." | *(cut)* | Obvious: "there is no P0". Report comment, 25 Oct 2026 |
| L5 | "The axis starts at 0.55 because Random, with Random for all players, wins 0.50 in Whist (per team), 0.26 in Go Fish and 0.51 in Scopa." | *(cut)* | Explaining an axis range: "trivially irrelevant". Report comment, 22 Nov 2026 |

### Stock language and empty framing

| ID | Old | New | Note |
|---|---|---|---|
| L6 | "because a successful ask keeps the turn, and they land almost twice as many successful asks" | "because a successful ask means the player gets another turn." | "This is dreadful." Figurative verbs; see L22–L25. Report comment, 25 Oct 2026 |

### Repetition

| ID | Old | New | Note |
|---|---|---|---|

### Encoded wording

| ID | Old | New | Note |
|---|---|---|---|
| L7 | "The first columns are the tenfold steps and the last is the whole range." | "The table shows how much each win rate changes from 1000 to 10,000 iterations, from 10,000 to 100,000, and from 1000 to 100,000." | Name the actual comparisons: "please rephrase into human". Rewrite accepted, 22 Nov 2026 |
| L8 | "Legal actions per decision, from every decision by every player (the data behind choice.csv), for comparison with Cardstock's branching factors." | "Legal actions per decision (i.e. action branching factor)" | Say what it is, not where it came from. Report comment, 25 Oct 2026 |
| L9 | "The Whist gap under Random (0.43 vs 0.56) comes from the fixed dealer in seat 4" | *(cut)* | "What does this sentence mean? Probably remove and let the data speak for itself." Report comment, 25 Oct 2026 |

### Rhetorical shapes

| ID | Old | New | Note |
|---|---|---|---|
| L10 | "It appears in every tree-search agent, and Flat MC shows it least." | "It appears in every search agent." | Tacked-on contrast clause: "this structure is abhorrent to me". Report comment, 25 Oct 2026 |

### Logic and evidence

| ID | Old | New | Note |
|---|---|---|---|
| L11 | "so seats 2+4 win 56%" | *(state the reason: the dealer gets the turned-up trump card)* | "If you say 'so', then you need to explain the reason." Report comment, 25 Oct 2026 |
| L12 | "by the same test as above" | *(name the test)* | "What test above?" See V10. Report comment, 22 Nov 2026 |
| L13 | "Each condition uses the same seeds at every budget" | "replays the same deals (the same per-game seeds)" | Name exactly what is matched; James doubted the claim as worded. Rewrite accepted, 22 Nov 2026 |
| L14 | "Neither IS agent differs significantly from Flat MC either." | *(cut)* | "Keep this summary focused on the main point." See also V13. Report comment, 25 Oct 2026 |

### Tone

| ID | Old | New | Note |
|---|---|---|---|
| L15 | "Next checks: …" (in a caption) | *(cut)* | "This is not the place to speculate on next steps. Keep the caption focused on the results, and what they say." Report comment, 25 Oct 2026 |
| L16 | "Next: the comparison with Cardstock and the bounds-IS system." | *(cut)* | Speculation on next steps. Report comment, 25 Oct 2026 |

### Mechanics

| ID | Old | New | Note |
|---|---|---|---|
| L17 | "All parameters: recommendations per value, pooled over every setting" | "This shows all the recommendations for each parameter summed over all settings. The counts are the number of times each was picked" | "Label: noun-stack" caption: "horrendous LLM-isms". Report comment, 6 Nov 2026 |

### Formatting

| ID | Old | New | Note |
|---|---|---|---|

### Technical text

| ID | Old | New | Note |
|---|---|---|---|
| L18 | "slower per decision" | "slower per 1000 iterations" | Use the unit actually measured. Report comment, 25 Oct 2026 |
| L19 | "Fished keeps only the first kind and FishedVoids the first two" | *(rename the conditions after what the player knows: All / SeenVoids / Seen)* | See V12. Report comment, 22 Nov 2026 |
| L20 | "has every seat Random" | "has Random for all players" | Report comment, 25 Oct 2026 |

### Word choice

Single-word or short-phrase swaps and bans. Reviewers should treat these as find-and-replace candidates, checked in context.

| ID | Old | New | Note |
|---|---|---|---|
| L21 | seat | position | "Generally prefer 'position' to 'seat'." 25 Oct 2026 |
| L22 | land (as a verb) | *(the plain verb: get, win, make)* | Forbidden. 25 Oct 2026 |
| L23 | carry (as a verb) | *(the plain verb)* | Forbidden. 25 Oct 2026 |
| L24 | pin (as a verb) | *(the plain verb)* | Forbidden. 25 Oct 2026 |
| L25 | honest (as an adjective) | *(cut, or the literal word: accurate, fair, unadjusted)* | Forbidden. 25 Oct 2026 |
