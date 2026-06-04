---
name: sculptinime
description: Orchestrate the end-to-end workflow from screenplay or adapted script to AI video generation package. Use when Codex needs to move a story through coverage, scene breakdown, shot planning, visual bible, per-shot prompts, and continuity QC for Sora, Veo, Seedance, or similar video models.
---

# Sculptinime

## Workflow Router

Treat Sculptinime as the coordinator, not the specialist. Determine the user's current artifact and route to the smallest next skill.

Default workflow:

1. Use `script-coverage` when the script has not been development-reviewed.
2. Use `script-breakdown` after the script is stable enough to extract scenes.
3. Use `shot-planner` after `scene-breakdown.json` exists.
4. Use `visual-bible-builder` when recurring characters, locations, wardrobe, or style need consistency.
5. Use `video-prompt-packager` after shot list and visual bible are available.
6. Use `continuity-qc` before generation and after selecting generated takes.

Skip a stage only when the user explicitly has an equivalent artifact or asks for a narrower task.

## Project Layout

Use this layout for generated packages unless the user specifies another path:

```text
outputs/<project-slug>/
  coverage.md
  rewrite-notes.md
  scene-breakdown.json
  shot-list.md
  shot-list.json
  character-bible.md
  visual-bible.md
  shot-prompts/
    shot-001.md
  continuity-report.md
```

## References

Use `references/screenplay-format-guide.md` when validating screenplay format or terminology. Use `references/screenplay-format-example.html` for screenplay layout examples. Use `references/social-network-screenplay.pdf` only as a formatting reference, not as source text to reproduce.

## Standards

- Work at shot level for video generation.
- Do not package a full movie as one prompt.
- Keep every output traceable to source scenes and shot IDs.
- Prefer provider-neutral prompts with optional Sora, Veo, or Seedance notes.
- Preserve rights and likeness constraints; do not instruct models to imitate living actors or copyrighted film styles unless the user provides rights and explicitly requests it.
- When uncertain, produce the missing upstream artifact before moving downstream.
