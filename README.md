# Generative Short Video Production — Free Skill

> Original work by [laoanbest-coder](https://github.com/laoanbest-coder). If you build on this skill, please keep the attribution and mark your changes — the Apache 2.0 license requires both.

An agent skill that turns a story into a finished AI-generated short video (30–120 seconds) without the usual failure modes: characters that drift, actions that land on the wrong character, props that change mid-clip, and fake text the generator invents.

It distils a production workflow refined shot by shot on real short films: lock the references first, give each action to one character, check props frame by frame, chain segments from the previous shot's end frame, and disclose the generator habits you could not fix.

## Who it is for

- Creators making short AI videos for TikTok, Reels, Shorts, or Bilibili.
- Anyone whose generated clips keep breaking character consistency or continuity.
- Agent builders who want a reusable video-production workflow instead of one-off prompts.

## What is in this repo

| File | What it is |
| --- | --- |
| `SKILL.md` | The skill itself: when to use it, inputs, the five-step workflow, hard rules, and edge cases. |
| `examples/30s-short-example.md` | A complete worked example: a 30-second short with story, shot list, prop checks, and a delivery checklist. |
| `LICENSE` | Apache 2.0. |

## Install

The repo root is the skill folder, and the repo name matches the skill's `name` field (`generative-short-video-production`), so a clone already has the right folder name — the folder name must match the skill's `name` field (required by the Agent Skills spec). Paths were checked against each tool's docs in November 2026; if a path has moved, check your agent's docs.

| Agent | Personal (all projects) | Project (this repo only) |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/generative-short-video-production/` | `.claude/skills/generative-short-video-production/` |
| Cursor | `~/.cursor/skills/generative-short-video-production/` | `.cursor/skills/generative-short-video-production/` |
| Codex CLI | `~/.agents/skills/generative-short-video-production/` | `.agents/skills/generative-short-video-production/` |
| Gemini CLI | `~/.gemini/skills/generative-short-video-production/` | `.gemini/skills/generative-short-video-production/` |

Copy the folder (replace the destination with the path for your agent):

```bash
git clone https://github.com/laoanbest-coder/generative-short-video-production /tmp/generative-short-video-production
cp -r /tmp/generative-short-video-production ~/.claude/skills/generative-short-video-production
```

Or install it with your agent's own command:

- **Codex CLI**: in Codex, run `$skill-installer` and paste `https://github.com/laoanbest-coder/generative-short-video-production`.
- **Gemini CLI**: `gemini skills install https://github.com/laoanbest-coder/generative-short-video-production --consent`

One shared location: `~/.agents/skills/` is read natively by Codex, Cursor, and Gemini CLI, and by Claude Code as a fallback — one install there is picked up by several agents.

After installing, restart the agent if the skill does not show up, then check it is listed (`/skills` in Claude Code and Gemini CLI, the Skills list in Cursor, `/skills` in Codex).

## How it is used

The agent loads the skill automatically when your request matches its description. Say things like:

- "Make a 60-second video about a baker and a robot"
- "The cat keeps turning into a different cat in shot 3 — fix the character"
- "Check the coin close-up, it looks wrong in the middle of the clip"
- "Assemble the six clips, add narration, and tell me the final duration"

Or invoke it by name (`/generative-short-video-production` in Claude Code and Codex, `/` then the skill name in Cursor).

## Input → output example

**Input**: "A 30-second vertical short. A night-shift baker, Mara, has one loaf left at 3 a.m. A small delivery robot, Pip, rolls in with the last ticket of the night. Warm, soft 3D. Narration in English."

**Output**: three 10-second segments chained end-frame to end-frame, the loaf checked at five timestamps, the ticket text ("No. 27") verified unchanged, narration mixed to the agreed loudness, and a delivery note listing what was fixed and what the generator still gets wrong.

The full worked version — story, shot list, prop checks, narration copy, and delivery checklist — is in [`examples/30s-short-example.md`](examples/30s-short-example.md).

## Limitations

- It cannot fix a generator's built-in habits (fake text on packaging, extra background objects, blur-filled edges). The skill tells you to disclose them, not pretend they are gone.
- It assumes your generator produces about 10 seconds per call. If yours produces longer clips, plan in longer segments.
- It needs one reference image per character. Without one, it will ask for one instead of guessing.
- It does not shoot live action and it does not do photorealistic VFX.
- No video generator, voice, or editing tool is bundled — you use whatever tool you already have. The skill is the workflow, not the tools.

## Free version, Apache 2.0 — a deliberate trade-off

This free version is released under the Apache License 2.0 on purpose: maximum distribution, so the workflow can spread and be improved in the open. Apache 2.0 means anyone may use, modify, and re-sell it — but they must keep the copyright and attribution notices and mark any files they changed. That is the price of a free version that travels, and it is stated here rather than hidden. A future Pro version (finer checklists, batch-production scripts, ready-made prompt packs) will ship under a commercial license and will not be Apache 2.0. If you build on this free version, keep the Apache notice with it.
