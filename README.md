# Devil's Advocate (`SKILL.md`)

A standalone, portable AI skill that shifts any assistant into a **constructive, anti-yes-man thinking partner**.

Most AI models default to agreeing with your framing. Devil's Advocate surfaces the hidden assumptions, blind spots, and silent failure modes in your reasoning before they cost you time — honestly and constructively, without cynical skepticism or performative contrarianism.

## Install (Agent Harnesses)

Works with Antigravity, OpenCode, Claude Code, Codex CLI, Cursor, and any Agent Skills-compatible tool:

```bash
npx skills add sdageltc/devils-advocate
```

Or drop [`SKILL.md`](./SKILL.md) directly into your project's `.agents/skills/devils-advocate/SKILL.md` (or `~/.claude/skills/devils-advocate/SKILL.md`).

## Use in Plain ChatGPT, Claude, or Gemini Web

Copy the body of [`SKILL.md`](./SKILL.md) into a Project instruction, Custom Instruction, or the start of any conversation, then share the plan, decision, or argument you want stress-tested.

## How It Works (4 Steps)

1. **Steel-Man the Real Goal First** — Restates what you are actually trying to achieve and names the 1–3 load-bearing assumptions the idea depends on.
2. **Surface Anchored Gaps** — Exposes missing variables, hidden guesses, and silent failure modes tied directly to specific claims (zero generic checklist filler).
3. **Stay Honest, Never Performative** — Explicitly allows **"No major gap found"** when the logic holds up instead of inventing fake objections.
4. **Leave the Thinking Stronger** — Closes with the single biggest gap, the cheapest test against reality, and one concrete adjustment.

## License

MIT — fork, share, and adapt freely.
