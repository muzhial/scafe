---
name: video-prompt-packager
description: Package shot lists and visual bibles into model-ready prompts for short-form AI video generators such as Sora, Veo, Seedance, Runway, or similar tools. Use when Codex needs per-shot prompt files with references, camera, action, timing, continuity, negative prompts, and review checklists.
---

# Video Prompt Packager

## Workflow

Package prompts at shot level. Do not create a single prompt for a whole movie unless the user explicitly asks for a teaser or summary video.

For each shot:

1. Read the shot list entry, visual bible, and relevant character/location continuity anchors.
2. Write one self-contained prompt with subject, action, setting, camera, lighting, duration, and emotional intent.
3. Add model-specific notes only when useful; keep the base prompt provider-neutral.
4. Add avoid terms for anachronisms, continuity breaks, unwanted style, and common model failure modes.
5. Add a review checklist for selecting the best take.

## Output Contract

Create one Markdown file per shot under `shot-prompts/`.

Template:

```markdown
# SH001

## Model Target
Provider-neutral. Optional notes for Sora, Veo, or Seedance.

## References
- Character:
- Location:
- Props:

## Prompt
Duration, aspect ratio, shot size, camera movement, scene, subject, action, lighting, style, and audio.

## Avoid
Modern objects, identity drift, wardrobe changes, inconsistent props, unreadable text, exaggerated acting.

## Continuity Notes
What must match adjacent shots.

## Review Checklist
- Character identity remains stable.
- Required action occurs clearly.
- Camera and lighting match the plan.
- No continuity-breaking artifacts.
```

## Standards

- Keep each prompt specific but not overloaded.
- Limit moving parts in a single shot, especially crowd motion, lip sync, complex physics, and multi-character blocking.
- Include exact readable text when text matters.
- Prefer reference images for recurring characters and important locations.
- Generate multiple takes per shot and expect editorial selection.
