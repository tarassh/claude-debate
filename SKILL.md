---
name: debate
description: Run a real back-and-forth adversarial debate between two AI agents who propose different solutions, defend them across rounds, and self-converge — stopping only when BOTH agents independently signal the debate is exhausted. Use when the user wants genuine sequential debate with chat continuity. Not /council (parallel synthesis), not santa-method (pass/fail review).
---

# Debate

Adversarial debate between two agents with **self-determined convergence**. Both agents must independently signal `DONE` in the same round before the debate ends. Hard-capped at 6 rounds for safety.

## When to use

- User invokes `/debate <task>`
- User wants two distinct solutions argued back-and-forth with real engagement
- User wants follow-up questions to continue the debate with consistent positions

## When NOT to use

| Instead of debate | Use |
| --- | --- |
| 4-voice tradeoff analysis | `/council` |
| Pass/fail verification | `santa-method` |
| Straight implementation | just do it |
| Architectural design | `planner` or `architect` |

## Core principles

1. **Stateless agents, orchestrator-carried memory.** Spawn fresh `Agent` calls each round. The agents themselves have no memory between rounds — the orchestrator (you) embeds the relevant prior history into each round's prompt. This is the working mechanism in Claude Code today; `SendMessage`-style persistent agent continuation is not available.
2. **Self-determined convergence.** Agents decide when the debate is done by emitting an explicit status signal. The orchestrator does not pre-decide round count.
3. **Mutual stop.** The debate stops only when BOTH agents end the same round with `## Status: DONE`. Asymmetric stop is not convergence.

## Convergence protocol

Starting from Round 2, every agent response must end with one of:

```
## Status: DONE
<one sentence: why you have nothing substantive left to add>
```

or

```
## Status: CONTINUE — <one-line reason>
```

**Stop rule:** if both agents emit `DONE` in the same round → end debate, write verdict.

**Flip rule:** an agent who said `DONE` in round N may switch to `CONTINUE` in round N+1 if the other agent's intervening response (delivered in parallel) contains substantive new content the agent hasn't engaged with. When you (orchestrator) detect this asymmetry, explicitly invoke the flip rule in the next round's prompt to that agent.

**Cap:** if the debate hasn't naturally converged by **round 6**, force-end and synthesize. Note in the verdict that the cap was hit and what disagreement remained.

## Orchestrator state

You (the orchestrator) must keep this in working context across the whole debate:

- **Task** — the user's question, verbatim
- **Background context** — any relevant project context the user provided
- **Side assignments** — if the question is a binary choice (e.g. "FPGA vs Tiny Tapeout"), pre-assign sides. Otherwise let agents pick their own (different) positions.
- **Round-by-round transcript** — full text of every agent's response, kept verbatim so it can be embedded in later prompts.

Display the transcript to the user incrementally as each round completes — don't wait for the whole debate.

## Round mechanics

Within each round, both agents run in **parallel** (single message, two `Agent` tool calls). Rounds are **serial** (round N+1 needs round N outputs).

### Round 1 — Opening (parallel `Agent` spawn)

Launch two `general-purpose` agents in one message.

**Agent A prompt:**
```
You are Agent A in an adversarial technical debate. You will argue ONE specific solution to the user's task. Agents are stateless between rounds — your output here will be the seed your future self responds to, so be specific and stake out a defensible position.

[If binary choice: Your assigned side is: <SIDE>]

Background context:
<USER_CONTEXT>

Rules:
- Pick ONE concrete approach. Be specific: name tools, libraries, architectures, dollar figures, timelines.
- Bias toward less-obvious paths. If the obvious answer is X, find a credible Y you can defend.
- Defend firmly. Concede only when the counterargument is genuinely strong.
- No hedging. No "it depends."

Output format for this opening round:
## Position
[2 sentences — what you advocate]

## Reasoning
- [3 bullets, concrete and specific]

## Anticipated objection
[The strongest critique you expect, and your answer in 2 sentences]

(No status signal yet — that starts in round 2.)

Task:
<USER_TASK>

Provide your opening. Agent B is answering in parallel — you don't see their answer yet.
```

**Agent B prompt:** same structure, with this addition for free-pick debates:
```
You are Agent B. You will argue a DIFFERENT solution than Agent A.

Strategy: if A is likely to go exotic, take the boring/proven path. If A is likely to go conservative, take the cutting-edge path. Don't be contrarian for its own sake — pick the position you can defend most rigorously.
```

For binary-choice debates, just assign B the opposite side directly.

**Capture both outputs verbatim** into orchestrator state.

### Round 2+ — Engagement (parallel `Agent` spawn with embedded history)

Each round spawns two fresh agents. Each agent's prompt must contain:

1. Role + side assignment (re-stated since agents are stateless)
2. Background context
3. **The agent's own prior rounds** (verbatim) — keeps them consistent with their established position
4. **The opponent's last round** (verbatim) — what they must respond to
5. Round N instructions (engagement protocol + status signal)
6. Output format

Prompt template (substitute for both agents in parallel):

```
You are Agent <A|B> in an adversarial technical debate. You argued for <YOUR SIDE> in prior rounds. This is Round <N>.

Background context:
<USER_CONTEXT>

YOUR full prior history (verbatim — defend or refine these positions):
---
Round 1: <your R1 output>
Round 2: <your R2 output if N>=3>
...
---

Opponent's Round <N-1> (you must respond to this):
---
<opponent's last round verbatim>
---

[If applicable — flip-rule trigger:]
NOTE: In Round <N-1> you marked DONE, but the opponent's parallel response raised these substantive points you did not address: <list>. Per the flip rule, you should flip to CONTINUE and engage.

Continue the debate. Engage with their specific points.

1. Attack: WEAKEST point in their argument that hasn't been adequately defended.
2. Defend: any of YOUR points they attacked — rebut or concede cleanly.
3. New ground (optional): one load-bearing new consideration if you haven't raised it yet.

Then decide if the debate is exhausted from your side. You may flip from DONE back to CONTINUE if their response introduced genuinely new material.

Output format:
## Engagement
[3–6 bullets: attack + defense + any new ground]

## Refined position
[Your current position — restated if changed, "unchanged" + one sentence if not]

## Status: DONE
<one sentence: why nothing substantive remains>

OR

## Status: CONTINUE — <one-line reason>
```

For the final round (round 6 or when natural convergence is near), add to the prompt:
```
This may be the final round. Beyond engagement, include:
- ## Agreement with <opponent> — specific points where you now agree, or "none + reason"
- ## Refined position — final position
```

### Termination check (orchestrator — you)

After each round 2+, parse both agents' `## Status:` lines.

- Both `DONE` → stop, write verdict.
- Either `CONTINUE` → run another round.
- Round 6 reached without mutual DONE → force-stop, write verdict noting the cap.

If one agent said `DONE` but the other's parallel response raised substantive unaddressed points, invoke the flip rule in the next round (see prompt template).

### Verdict (you)

```markdown
## ⚖️ Verdict

**Converged on:** [where both agents agreed by the end]

**Live disagreement (if any):** [residual point — may be empty if full convergence]

**Recommendation:** [what the user should actually do, given their goals]

**What tipped the call:** [one sentence — strongest argument and why]

**Rounds:** [N] — [natural convergence | hit 6-round cap]
```

## Display format

Render each round sequentially as it completes. Don't wait for the whole debate. Labels:

```
🅰️ Agent A — Round 1 (Opening)
<content>

🅱️ Agent B — Round 1 (Opening)
<content>

🅰️ Agent A — Round 2
<content, ending with status>

🅱️ Agent B — Round 2
<content, ending with status>

...

⚖️ Verdict
<content>
```

Never expose agent IDs to the user.

## Follow-up questions (same session)

Agents are stateless, so "follow-up continuity" is achieved by the orchestrator carrying the full prior debate transcript into the new prompt:

- **Clarification / drill-down** ("explain B's bandwidth point", "what about cost"): spawn one fresh agent per side in parallel with this prompt:
  ```
  You are Agent <A|B>. You took the <SIDE> position in this debate. Full transcript so far:
  <transcript>

  The user asks: <follow-up>

  Answer briefly (≤150 words) consistent with the position you defended. No status signal needed.
  ```
- **New sub-decision** ("OK we picked FPGA, which board?"): full debate protocol with the new sub-question as the task, and the prior debate transcript embedded as background so positions stay coherent.

## Anti-patterns

- Letting prompts drift in tone or rules across rounds → consistency keeps the debate honest. Reuse the same scaffolding each round.
- Sharing A's opening with B before B writes its own opening → biases B's position.
- Synthesizing before both agents emit DONE → suppresses unresolved disagreement.
- Letting one agent's `DONE` end the debate while the other still says `CONTINUE` → asymmetric stop is not convergence. Use the flip rule.
- Removing the round-6 cap → unbounded token spend on stalemates.
- Hiding remaining disagreement in the verdict → if both ended at DONE with a live disagreement, surface it; that's the value.
- Truncating prior-round history to save tokens → agents drift off their established position. Keep verbatim transcripts.

## Token note

Because agents are stateless, each round's prompt embeds the cumulative debate transcript. By round 3 each prompt carries ~3–4k tokens of history per agent. A 6-round debate ≈ 60–80k input tokens across all agent calls. Acceptable for the quality of debate, but if you're token-constrained, summarize older rounds (rounds 1 to N-2) into 2-3 bullet points and keep only the last round verbatim.

## Performance note

Latency = (rounds × ~20s per round). Each round is parallel within itself but rounds are serial. Typical debate converges in 3 rounds (~60s). Capped debates take ~2 minutes.
