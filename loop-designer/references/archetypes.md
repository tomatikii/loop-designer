# Loop Archetypes

Most agentic loops are one of five shapes. Pick the closest so the user starts from a template, not a
blank page. Tell them which one and why it fits their idea.

## 1. Generate → Critique → Refine
**For:** making something — writing, design, code, images.
**Cycle:** draft → grade the draft against a quality bar → improve the weak parts → repeat.
**Needs most:** a sharp "definition of good" (the quality bar) and a check that can fail a draft.
**Example:** a blog post written in the user's voice; a landing page; a function that must pass tests.

## 2. Gather → Synthesize
**For:** research and information-gathering where you don't know up front what you'll find.
**Cycle:** search/read a source → note what's still missing → search again → stop when the questions
are answered.
**Needs most:** a clear list of questions that count as "answered," and a coverage check.
**Example:** a pre-sales-call company brief; a literature scan; competitor research.

## 3. Plan → Execute → Verify
**For:** multi-step "do things" tasks where the steps unfold as you go.
**Cycle:** break the goal into steps → do a step → check it worked → replan → repeat.
**Needs most:** a verifier per step (tests, acceptance criteria) and a safety cap on steps.
**Example:** building a software feature with a coding agent; a multi-step data migration.

## 4. Retrieve → Answer → Validate
**For:** answering from a body of data or documents.
**Cycle:** find relevant info → draft an answer → check the answer is grounded in the source → retry if
not.
**Needs most:** a grounding check (no claim without a source) and an escalation path when unsure.
**Example:** a support-reply drafter over a help centre; a Q&A bot over internal docs.

## 5. Monitor → Decide → Act
**For:** event-driven operations that watch for something and respond.
**Cycle:** watch for a trigger → decide against a rule → act → log → keep watching.
**Needs most:** a precise trigger, a decision rule, and a human gate on risky actions.
**Example:** flag overdue invoices and draft chasers; watch a feed and route items.

## Combining them
Real systems often chain archetypes: a Plan→Execute→Verify build loop whose "execute" step contains a
Generate→Critique→Refine loop. Pick the dominant shape first; nest only if it earns its keep.
