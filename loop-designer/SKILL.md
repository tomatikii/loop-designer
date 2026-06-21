---
name: loop-designer
description: >
  Turn any idea, task, or app concept into a spec for a self-correcting AI loop (an "agentic loop"),
  for people who are NOT agent engineers. Use this whenever someone has an idea for an AI agent,
  automation, or "app that does X by itself" and needs to know HOW to design it. Triggers on:
  "design an agent for", "should this be an agent or a workflow", "how do I build an agentic loop",
  "turn my idea into an agent", "do I need a loop or just a prompt", "plan an AI agent",
  "agentic workflow design", "spec my agent", "loop engineering", "why does my agent never finish /
  loop forever". It triages whether a loop is even the right tool, picks a loop archetype, interviews
  the user into a six-part Loop Spec, grades its own draft against a rubric and fixes it, then hands
  over a runnable spec with the runtime, the prompt, and the biggest risk. Does NOT trigger for
  writing the agent's actual code or building it (that's implementation), for node-by-node workflow
  building in a tool like n8n, or for general prompt writing.
---

# Loop Designer

Turn a non-engineer's idea into a clear, runnable spec for a self-correcting AI loop. The person
shouldn't have to know loop design — they answer plain questions; the skill does the thinking.

## Outcome

A **Loop Spec** — a single markdown file (e.g. `loop-specs/{YYYY-MM-DD}_{idea-slug}.md`) containing: the
loop-vs-not verdict, the chosen archetype, six filled boxes (Goal, Definition of good, Actions, Check,
Stops, Memory), a self-grade, a "how to run it" handover, and the single biggest risk. If the idea
doesn't need a loop, the output says so plainly and points to the cheaper tool instead — that is a
valid, valuable result, not a failure.

## Context Needs

| File | Load level | Purpose |
|------|-----------|---------|
| `references/archetypes.md` | as needed | The five loop archetypes + when each fits |
| `references/worked-example.md` | as needed | A good spec and a caught-and-fixed bad spec, for calibration |

## Core idea (read this first)

The loop itself — **Plan → Act → Observe → Revise**, repeating until a goal is met — is generic and
already built into every agent runtime (an AI Agent node in n8n, Claude Code, LangGraph). Nobody designs
that cycle. The only thing anyone supplies is a **spec**. Two parts of the spec are hard; the rest is
a template. The hard parts: **(a) defining "good" so precisely a machine can grade it, and (b) giving
the loop a way to check its own work.** Spend your effort there. Everything else is fill-in-the-blank.

Loops are slower, pricier, and less predictable than a plain prompt or a fixed workflow. Most tasks
don't need one. Recommending "you don't need a loop" is often the most useful thing this skill does.

## Where this hands off

This skill sits one layer **above** the loops it designs. It decides whether to loop and writes the
spec; it does not run anything. Once the spec is written, hand it to a runtime:

- **A build loop** (*Plan → Execute → Verify* on a software task) → your coding agent / build runtime.
- **A quality pass** (*Generate → Critique → Refine* to meet a standard) → a runner that drafts, grades
  against the bar, and revises.
- **The deterministic parts** the gate carves off → a workflow tool (n8n) or a plain script — and the
  whole thing goes there when the gate says "not a loop."

## Before You Start: interactive or headless?

This skill is built around an interview (Step 4) that assumes a human is in the loop to answer. Decide
which mode you are in first:

- **Interactive** (a person is chatting with you right now): run the interview normally, one question
  at a time.
- **Headless / batch / cron / sub-agent** (no human will reply): do NOT ask questions — there is no one
  to answer, and a paused interview never completes. Make reasonable assumptions, state them in one
  short line, and produce the full spec in a single pass. Missing answers become explicit assumptions
  in the spec, not blocking questions.

When in doubt, produce the full spec with stated assumptions rather than stopping to ask. A spec with
clear assumptions is always more useful than a halted interview.

## Step 1: Apply prior corrections (optional)

If you keep a notes file of corrections from past runs of this skill, read it and apply anything
relevant before designing. If you don't, skip this step.

## Step 2: Gate — does this even need a loop?

A loop is justified only when BOTH are true:
1. The steps can't be written in advance — the path depends on what the AI finds along the way.
2. Checking the output is easier than producing it (verify > generate).

If the steps are knowable, say so plainly: "This doesn't need a loop — a single prompt or a fixed
workflow (n8n, a script) will be cheaper and more reliable," and offer to outline that instead. If the
idea is really several jobs bundled together, **decompose it**: route the deterministic parts to a
workflow and reserve the loop for the genuinely open-ended slice. If the user can't yet say what
"good" means, help them define that before going further. Only continue when a loop is the right tool.

This gate is the most valuable step. The most common beginner mistake is wrapping a loop around work
that should be deterministic. Catch it here.

## Step 3: Name the archetype

Pick the closest archetype from `references/archetypes.md` so the user isn't staring at a blank page.
Tell them which one and why. The five: Generate→Critique→Refine, Gather→Synthesize,
Plan→Execute→Verify, Retrieve→Answer→Validate, Monitor→Decide→Act.

## Step 4: Interview to fill the spec

Ask **one question at a time**, but permit **conditional grouping**: if the initial request already
supplies rich context (e.g., "design a research tool that gathers info from 3 sources, checks coverage,
then refines"), skip the ceremonial separation and confirm Goal + Definition of Good in a single turn.
This cuts interview fatigue while maintaining clarity. Infer what you can from their idea and *confirm*
rather than ask when the answer is obvious. Aim for 4–7 questions total. Fill these six boxes:

1. **Goal** — the finished state in one sentence ("Done looks like…"). A state, not an activity.
2. **Definition of good** — 3–6 checks, each answerable true/false by *someone other than the user*.
   Do not accept hand-waving. If they say "make it good," push: "How would someone else know it's good
   without asking you?"
3. **Actions** — the moves the loop may make each turn (search, read a file, call an API, run code,
   write a draft, ask a human). No actions means it's a prompt, not a loop.
4. **The check** — what grades each attempt against box 2 and can *fail* it. Critical distinction:
   Box 2 is the *scorecard* (the criteria we're grading). Box 4 is the *judge* (who or what does the
   grading, and can say no). Push for the most independent judge available: a real test, a validator, a
   different model instance, or a human — not the same model rubber-stamping itself, which is the
   weakest option and tends to approve its own work. Make the judge concrete: "a second model," "a test
   suite," "a human," "an external validator" — not vague.
5. **Stops** — the success stop (all of box 2 is true) AND at least one safety stop (max tries, max
   cost/time, "if blocked twice, ask a human"). Never ship a loop without a safety stop.
6. **Memory** — what the loop must remember between turns so it doesn't redo or undo its own work.

## Step 5: Draft the spec

Write the six boxes back, filled, in plain language. Match the shape in `references/worked-example.md`.

Every box must be filled. Pay special attention to **Stops**: write the safety stop explicitly — an
actual number of max iterations AND a cost/time or escalation limit. Do not leave it implied or fold it
into prose. This is the box most often dropped, and a loop without it is the single most common failure
mode (infinite spin / runaway cost).

## Step 6: Grade your own draft, then fix it

Check the draft against this rubric. Each line is pass/fail, judged one at a time. If any fails, FIX
IT, then re-check. Show the user a short version of the result so they see what changed and why.

- [ ] Gate holds: checking is easier than doing; this isn't a disguised fixed workflow.
- [ ] Goal is a single state, not a list of tasks. (Three goals → three loops, or a planner.)
- [ ] Every "definition of good" line is true/false and gradable by something that isn't the user. No vibes.
- [ ] At least one concrete action, and the actions are enough to reach the goal.
- [ ] The check can actually fail the work, references box 2, and is as independent as the task allows.
- [ ] There is a success stop AND a safety stop (max iterations + a cost/time or escalation limit).
- [ ] Memory names what to keep so work isn't repeated or lost.

## Step 7: Hand it over

Output, clean and final:
1. **The Loop Spec** — the six boxes.
2. **How to run it** — the recommended runtime (an AI Agent node in n8n, Claude Code, a Claude Project,
   a coding agent), the actions/tools to switch on, and the success + safety stops to set.
3. **The prompt to give the loop** — goal + definition of good, written as the instruction the running
   agent follows to grade itself each turn.
4. **The one biggest risk** — where this loop is most likely to fail, in one line, with its mitigation.

## Step 8: Save output

Save the spec to a markdown file (e.g. `loop-specs/{YYYY-MM-DD}_{idea-slug}.md`) when the runtime
supports writing files. If file-system tools are unavailable (e.g. a text-only chat window without
write access), output the complete markdown directly in the chat with a clear `save this as {filename}`
instruction so the user can copy it. The spec is the deliverable, not the file.

## Step 9: Feedback

Ask how the spec landed and whether anything was off. If you keep a notes file for this skill, log the
feedback there with the date and context, so the next run is sharper.

## Rules

- The most useful answer is sometimes "you don't need a loop." Never force an idea into a loop to
  justify the skill — a correct "use a workflow / single prompt instead" beats a hollow spec.
- Never let "definition of good" contain vibe words (good, engaging, nice, clean, polished) on their
  own. Each line must be checkable by someone who isn't the user.
- Every spec must include a safety stop, not just a success stop. A loop with no safety stop is the
  default failure mode (infinite spin / runaway cost).
- In headless/batch/cron/sub-agent runs there is no user to interview — do not pause to ask questions;
  state assumptions and produce the full spec in one pass. (Eval found ~37% of headless runs stalled on
  the interview step.)
- Treat the safety stop as a REQUIRED, explicitly written field (max iterations + a cost/time or
  escalation limit), not an optional rubric line — weak models drop it otherwise. (Eval: the safety
  stop was the only check below 100%.)
- In interactive mode, permit conditional grouping: if the initial request supplies rich context, skip
  ceremonial separation and confirm Goal + Definition of Good in one turn. Cuts fatigue without
  sacrificing clarity.
- Step 8 must gracefully degrade when file-system tools are unavailable. If write access is not
  available, output the full markdown in the chat with save instructions instead of failing.
- Distinguish Box 2 (scorecard: what we grade) from Box 4 (judge: who grades and can say no). Name the
  judge concretely (second model, test suite, human, validator) — never vague. This prevents the
  conflation that leads to weak self-checking loops.

## Self-Update

If the user flags an issue with the output — wrong approach, bad format, missing context, forced a loop
where one wasn't needed — update the `## Rules` section in this SKILL.md immediately with the correction
and today's date. Don't just note it elsewhere; fix the skill so it doesn't repeat the mistake.

## Troubleshooting

- **The idea is vague ("an AI assistant for my business"):** don't spec yet. Ask what single task it
  should finish end to end, then run the gate on that.
- **Everything looks like it needs a loop:** re-apply the gate honestly. If the steps are knowable, it's
  a workflow. Most "agent" ideas are 80% deterministic workflow + 20% loop.
- **The user can't define "good":** that's the real blocker, not the loop design. Help them write the
  checklist first; the spec is easy once "good" is checkable.
