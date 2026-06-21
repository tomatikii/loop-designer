# Loop Designer

**Turn an idea into a runnable spec for a self-correcting AI loop — without being an agent engineer.**

Most "AI agent" ideas aren't agents. They're a fixed set of steps wearing a costume. A loop (an agent
that keeps running itself until the job is done) is slower, pricier, and less predictable than a plain
prompt or a simple workflow. Most tasks don't need one.

Loop Designer is a skill that does two things people usually get wrong:

1. **It checks whether you even need a loop.** Half the time the honest answer is no — use a workflow or
   a single prompt and save the cost. Shipping that verdict is the point, not a failure.
2. **When a loop is right, it writes the spec for you.** You answer a few plain questions; it produces a
   six-box spec you can hand straight to a runtime.

You don't supply the loop. Every agent runtime already has the `Plan → Act → Observe → Revise` cycle
built in. The only thing anyone supplies is a spec — and two parts of that spec are where every loop
lives or dies: defining "good" so a machine can grade it, and giving the loop a way to check its own
work. This skill spends its effort there.

## What you get

A **Loop Spec**: the loop-vs-not verdict, the chosen archetype, and six filled boxes —

| Box | What it pins down |
|-----|-------------------|
| **Goal** | The finished state, in one sentence |
| **Definition of good** | 3–6 checks a *stranger* could tick true/false (no vibes) |
| **Actions** | The moves the loop may make each turn |
| **The check** | An independent judge that can actually fail the work |
| **Stops** | A success stop **and** a safety stop (max tries + cost/time limit) |
| **Memory** | What carries between turns so work isn't redone or undone |

Then it grades its own draft against a rubric, fixes what fails, and hands over the runtime to use, the
prompt to give the loop, and the single biggest risk with its mitigation.

## The five archetypes

Most loops are one of five shapes. The skill picks the closest so you start from a template, not a
blank page:

- **Generate → Critique → Refine** — making things (writing, design, code)
- **Gather → Synthesize** — research with unknowns
- **Plan → Execute → Verify** — multi-step tasks that unfold as you go
- **Retrieve → Answer → Validate** — answering from documents or data
- **Monitor → Decide → Act** — event-driven operations

## Install (Claude Code)

Copy the `loop-designer/` folder into your skills directory:

```
.claude/skills/loop-designer/
```

That's it. The skill triggers on phrases like *"design an agent for…", "should this be an agent or a
workflow?", "do I need a loop or just a prompt?", "spec my agent", "turn my idea into an agent"*.

## Use it anywhere else

The skill is plain markdown. In any other assistant (a Claude Project, a custom GPT, an n8n AI Agent
node), paste `loop-designer/SKILL.md` as the system instruction and keep the two files in
`references/` on hand for the archetypes and the worked example. Then describe your idea in plain words.

## What's inside

```
loop-designer/
├── SKILL.md                     The method: gate → archetype → interview → spec → self-grade → handover
└── references/
    ├── archetypes.md            The five loop shapes and when each fits
    └── worked-example.md        One clean spec, one caught-and-fixed bad draft, one "no loop" verdict
```

## A note on honesty

The skill is built to talk you *out* of a loop when a loop is the wrong tool. That is its most valuable
move. If you came here to build an autonomous agent and leave with a five-node workflow instead, it did
its job.

## Credit

Created by **Hatem Al-Gifaeeri** ([tomatikii](https://tomatikii.com)). Part of a larger agent operating
system, packaged here as a standalone skill you can drop into your own setup.

Released under the MIT License — use it, fork it, adapt it.
