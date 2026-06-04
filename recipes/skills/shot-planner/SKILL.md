---
name: shot-planner
description: Turn a screenplay scene or scene-breakdown JSON into a shot list and storyboard-ready plan for short video generation. Use when Codex needs shot IDs, duration, shot size, camera movement, composition, action, dialogue or audio, transitions, and continuity notes.
---

# Shot Planner

## Workflow

Plan shots for generation and editing, not for one giant prompt. Favor short, controllable shots with clear action and minimal simultaneous complexity.

For each source scene:

1. Identify the scene's emotional and informational beats.
2. Split beats into shots of roughly 3-8 seconds by default.
3. Choose shot size, camera movement, and composition that serve the beat.
4. Preserve screen direction, character positions, props, wardrobe, and lighting continuity.
5. Include dialogue or audio only where it belongs in that shot.
6. Mark shots that need reference images or extra continuity care.

## Output Contract

When writing files, output both `shot-list.md` for humans and `shot-list.json` for downstream packaging.

`shot-list.json` shape:

```json
{
  "project_title": "Title",
  "source_scene_breakdown": "scene-breakdown.json",
  "shots": [
    {
      "shot_id": "SH001",
      "scene_id": "SC001",
      "duration_seconds": 6,
      "shot_size": "medium shot",
      "camera_movement": "slow push-in",
      "composition": "subject framed center-left",
      "action": "Visible action in this shot.",
      "dialogue_or_audio": "Dialogue, voice-over, or sound cue.",
      "transition": "cut",
      "continuity_notes": ["required consistency"]
    }
  ]
}
```

## Standards

- Use stable IDs: `SH001`, `SH002`, and so on.
- Do not combine multiple locations in one shot unless the model supports multi-shot generation and the user requested it.
- Prefer continuity over flashy camera movement.
- Use camera terms that video models commonly follow: wide shot, medium shot, close-up, tracking shot, dolly push-in, locked-off, handheld, over-the-shoulder.
- Keep each shot promptable as a standalone clip while retaining enough continuity notes for editing.
