# claude-debate

A Claude Code skill that runs a real back-and-forth adversarial debate between two AI agents on any technical question. Both agents must independently agree the debate is exhausted before it ends.

Unlike parallel-then-synthesize approaches (`/council`, multi-voice reviews), `/debate` runs **sequential rounds** where each agent sees and responds to the other's argument. The debate stops when both agents independently emit a `DONE` status — not when a fixed round count is reached.

## What you get

- **Two agents arguing different solutions** to a task you provide
- **Sequential rounds:** opening → rebuttal → convergence
- **Self-determined stopping:** debate ends when both agents agree it's exhausted (typically 3 rounds), hard-capped at 6
- **A verdict from the orchestrator:** what they converged on, what's still live, and what you should actually do
- **Follow-up continuity:** ask drill-downs and the agents respond in-character with prior debate context

## Install

```bash
mkdir -p ~/.claude/skills/debate
curl -L https://raw.githubusercontent.com/tarassh/claude-debate/main/SKILL.md \
  -o ~/.claude/skills/debate/SKILL.md
```

Or clone and symlink:

```bash
git clone https://github.com/tarassh/claude-debate.git
ln -s "$PWD/claude-debate/SKILL.md" ~/.claude/skills/debate/SKILL.md
```

Restart your Claude Code session. The skill registers automatically.

## Use

In Claude Code:

```
/debate <your question>
```

Examples:

```
/debate should we use Postgres or DynamoDB for the user table
/debate FPGA or Tiny Tapeout for a custom AI accelerator
/debate REST vs gRPC for our internal services
```

Claude will spawn two agents in parallel, run sequential rounds until they converge, and write a verdict.

## How it works

1. **Round 1 — Opening.** Two agents are dispatched in parallel. Each picks a different concrete approach and defends it. Neither sees the other's answer yet — this prevents anchoring.
2. **Round 2+ — Engagement.** Each agent receives the other's prior response and must (a) attack the weakest unaddressed point, (b) defend their own attacked points, (c) optionally introduce new ground. They end with `## Status: DONE` or `## Status: CONTINUE`.
3. **Convergence.** Debate stops when **both** agents emit `DONE` in the same round. If one says DONE while the other's parallel response raises substantive new points, the DONE agent flips to CONTINUE next round.
4. **Hard cap:** 6 rounds. If hit, the verdict surfaces the unresolved disagreement explicitly.
5. **Verdict.** The orchestrator synthesizes: converged path, residual disagreement, recommendation, what tipped the call.

## Design notes

### Why not `/council`?
`/council` (from Everything Claude Code) runs four voices **in parallel** with a single synthesis. Great for tradeoff analysis. Not actual debate — voices don't see or respond to each other.

### Why not `santa-method`?
`santa-method` is two **independent reviewers** who must both approve before output ships. Pass/fail verification, not adversarial debate over a question.

### Why mutual `DONE`?
A debate that ends when one side gives up is a capitulation, not a convergence. Mutual `DONE` means both sides agree the disagreement is exhausted — which is when the user actually has enough information to choose.

### Why the flip rule?
Both agents respond in parallel within a round, so an agent can mark `DONE` without having seen new attacks from the other's parallel response. The flip rule lets them re-engage when there's substantive new content — keeps convergence honest.

### Statelessness
Agents in Claude Code don't have persistent memory across `Agent` invocations. The orchestrator carries the debate transcript and embeds it into each round's prompt. This is more token-heavy than a chat-style persistent debate would be, but it works today with vanilla Claude Code primitives.

## Example

See [`examples/fpga-vs-tinytapeout.md`](examples/fpga-vs-tinytapeout.md) for a full 3-round debate transcript on choosing between FPGA and Tiny Tapeout for a custom AI accelerator project — converged on a sequenced hybrid neither agent originally proposed.

## License

MIT — see [LICENSE](LICENSE).
