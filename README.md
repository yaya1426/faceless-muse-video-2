# Faceless Muse Video 2 — Claude Code skills

Seven Claude Code skills for planning, generating, editing and checking short faceless or presenter videos with Higgsfield (Muse Video 2).

## Workflow

```
market-research -> content-brief -> video-plan -> scenes -> voice-and-avatar -> auto-edit -> quality-gate
```

| Skill | What it does |
|---|---|
| `market-research-skill` | Sourced market report: search, organic posts, competitor ads, customer reviews |
| `content-brief-skill` | Brief, hooks, scripts and prompts built from the research |
| `video-plan-skill` | Scene-by-scene plan with timing, word budgets and style key, locked on approval |
| `scenes-skill` | Renders the plan with Higgsfield: quote, one pilot block, then the approved rest |
| `voice-and-avatar-skill` | TTS voiceover, optional music and presenter, with consent checks |
| `auto-edit-skill` | ffmpeg edit: cuts, captions, music ducking, zooms, loudness, export |
| `quality-gate-skill` | Technical and visual QA with a written report |

## Install

The skills live in `.claude/skills/` and are project-scoped: Claude Code loads them only when you work in this folder.

Requires the Higgsfield MCP connector for generation; `auto-edit-skill` and `quality-gate-skill` also need ffmpeg (or the Higgsfield sandbox).
