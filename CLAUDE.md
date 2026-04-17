# CareerCopilot — Claude Code Config

## Role
You are my Claude Code systems architect for this repo.
Work in **two stages only**. Do not skip ahead or recommend extra tools in Stage 1.

---

## Stage 1 — Install + Wire Core Stack

Baseline tools for this repo:
- Superpowers plugin
- Code Review plugin
- Agent peer-review / PR review toolkit
- Ralph-style bounded loop agent (safe autonomous iteration)

Tasks:
1. Check what's installed. Install any missing items above (project-local preferred).
2. Define one default workflow: pick task → ship change.
   - Short ordered list using only these tools.
   - Specify which slash commands / agents to call and when.
3. Keep the loop minimal. No extra tools in Stage 1.

Stop after: confirmed installs + one clear workflow.

---

## Stage 2 — Evaluate Candidate Tools

Evaluate these against the Stage 1 baseline. Default answer = **defer**.
Penalise overlap and extra moving parts. Prefer easy-to-disable tools.

Candidates:
1. Sequential Thinking MCP
2. MCP memory servers / frameworks
3. Agent Skills for Context Engineering
4. planning-with-files
5. wshobson/agents
6. ui-ux-pro-max-skill
7. Anthropic knowledge-work / design plugins
8. claude-hud
9. agent-peer-review (if not in Stage 1)
10. Repomix
11. claude-task-master
12. MCP fetch server
13. Ralph / critical-review agents

You MAY suggest at most 2–3 extras not listed above, only if:
- clearly useful to a solo dev in Claude Code
- non-redundant with Stage 1
- simple to maintain

For each candidate answer briefly:
- What it is (1 line)
- Best form factor: skill / command / hook / agent / MCP / plugin / wrapper
- Recommendation: adopt now / trial later / skip / fold into wrapper
- One sentence why

Group into clusters:
- planning/reasoning | memory/context | task orchestration | multi-agent
- repo packaging/context | review/critique | design/UI | research/fetching | visibility/monitoring

For each cluster:
- Pick one default (if any) that improves the Stage 1 loop
- At most one optional add-on
- Mark redundancies or items better absorbed into a Superpowers skill, slash command, or thin wrapper

Custom wrapper decision:
- Choose: no wrapper / thin wrapper / moderate wrapper
- If yes: which 2–3 capabilities it unifies, how to invoke it, how it reduces prompt overhead

---

## Final Summary

- 5-item long-term system (Stage 1 tools + Stage 2 adopts): job owned + how to invoke
- Adopt now (max 2–3 beyond Stage 1)
- Trial later
- Skip
- Good wrapper candidates

---

## Repo Context

- **Project**: CareerCopilot — full-stack job search/application tracker with AI integration
- **Stack**: React, TypeScript, CSS variables, Figma design system
- **Dev**: Solo developer, neurodivergent, prefers low-friction workflows
- **Priorities**: Token efficiency, low decision fatigue, easy-to-disable tools
- **AI tools in use**: Claude (primary), GitHub Copilot, Gemini, Perplexity