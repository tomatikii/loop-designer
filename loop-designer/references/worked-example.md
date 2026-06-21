# Worked Examples

Two examples to calibrate against: one good spec, and one where the self-grade caught a bad draft and
fixed it. The point of the second is to show what a *failed* rubric line looks like and how to repair it.

## Example A — a clean spec (Generate → Critique → Refine)

**Idea:** "Turn my messy voice memos into publish-ready blog posts in my style."

**Gate:** Needs a loop. You can't pre-write the steps (depends on the memo), and judging a post is
easier than writing one. Justified.

**Loop Spec**
1. **Goal:** A blog post drafted from the memo that clears the publish-ready bar, waiting for one-click
   approval.
2. **Definition of good:** passes all 5 written voice rules · opens with a hook in the first 2 lines ·
   600–900 words · zero banned filler phrases · every claim traceable to the memo (no invented facts).
3. **Actions:** read transcript; read voice rules; write/revise draft; run a voice-rule self-check;
   flag for human approval.
4. **The check:** a second pass scores the draft against the 5 lines, line by line, and names what to
   fix; the writer then revises only the failed lines.
5. **Stops:** *success* — all 5 pass → human approval. *Safety* — max 4 revision rounds; then hand over
   the best draft with failing lines flagged.
6. **Memory:** the transcript, the voice rules, and which lines already passed.

**Biggest risk:** over-editing into something generic. Mitigation: lock the voice rules as the top
check so "sounds like me" can't be traded away.

## Example B — a caught-and-fixed bad draft

**Idea:** same as above. The first draft of box 2 was:

> "Reads well · sounds like me · good length · engaging."

**Self-grade — failed line:**
> ❌ "Every definition-of-good line is gradable by someone other than the user." — "reads well" and
> "engaging" are vibes; no one but the user can check them.

**Fix:** rewrite each line as something a stranger could tick true/false — the five concrete checks in
Example A. Re-grade: passes.

The lesson the skill should carry: vibe words in box 2 are the most common defect, and they hide
because they *sound* like criteria. Always test each line with "could someone who isn't you check this?"

## Example C — when the answer is "no loop"

**Idea:** "Email a PDF receipt to a customer every time they pay."

**Gate:** The steps are fully knowable (payment event → generate PDF → email it). Checking isn't harder
than doing. **This is not a loop.** Correct output: "Use a fixed workflow (n8n / a script) triggered by
the payment event — cheaper, instant, and reliable. A self-correcting loop would add cost and
unpredictability for no benefit." Then optionally sketch the workflow. Shipping this verdict is a win.
