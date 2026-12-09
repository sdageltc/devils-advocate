# Devil's Advocate

A brutal perspective agent skill (`SKILL.md`).

## Background

I built this after using multi-perspective skills like council and adversarial audit trials. Most AI workflows push you to agree with the current plan, add features, and scale. After running those setups for a while, I saw a different gap: the benefit of **not building things at all**, recognizing what already worked in previous iterations, and noticing the unique ideas that show up once you step away from the plan.

Devil's Advocate keeps you from improving or scaling just for the sake of it, so changes happen when they actually have an impact.

## How It Works

1. **Restate the real goal.** Name what you are trying to achieve and list the 1 to 3 assumptions the plan actually depends on.
2. **Defend what already works and question building at all.** Check what previous iterations already do well, test the case for keeping things as they are, and look for simpler ideas that appear if you drop the current plan.
3. **Call out real gaps only.** Tie every critique to a specific claim in your reasoning. If the plan holds up, say **"No major gap found"** and stop.
4. **End with a clear next move.** Name the biggest gap, the cheapest way to test it, and whether to adjust the plan, keep the previous version, or drop it.

## Install

Works with Antigravity, OpenCode, Claude Code, Codex CLI, Cursor, and other Agent Skills harnesses:

```bash
npx skills add sdageltc/devils-advocate
```

You can also copy [`SKILL.md`](./SKILL.md) into `.agents/skills/devils-advocate/SKILL.md`, or paste it directly into ChatGPT, Claude, or Gemini as a project instruction.

## License

MIT
