---
name: script-breakdown
description: Convert a screenplay, scene draft, or script HTML into a structured scene breakdown for AI video generation or production planning. Use when Codex needs scene-by-scene extraction of locations, characters, props, wardrobe, sound, readable text, dramatic function, and continuity requirements.
---

# Script Breakdown

## Workflow

Work from the script text, not visual HTML styling. Preserve scene order and scene headings exactly enough to trace back to the source.

For each scene:

1. Capture the scene heading and infer normalized location, interior/exterior, and time of day.
2. List speaking and visible characters separately when useful.
3. Extract props, wardrobe, set dressing, readable text, sound cues, and special continuity items.
4. State the scene's dramatic function in one sentence.
5. Note ambiguity that would block shot planning or video prompt generation.

## Output Contract

When writing files, output `scene-breakdown.json` with this shape:

```json
{
  "project_title": "Title",
  "source_file": "path/or/name",
  "scenes": [
    {
      "scene_id": "SC001",
      "heading": "INT. LOCATION - TIME",
      "interior_exterior": "INT",
      "location": "LOCATION",
      "time_of_day": "TIME",
      "characters": ["CHARACTER"],
      "visible_characters": ["CHARACTER"],
      "props": ["prop"],
      "wardrobe": ["wardrobe detail"],
      "set_dressing": ["set detail"],
      "sound": ["sound cue"],
      "readable_text": ["exact text shown on screen"],
      "dramatic_function": "What changes in this scene.",
      "continuity_notes": ["must remain consistent later"]
    }
  ]
}
```

## Standards

- Use stable IDs: `SC001`, `SC002`, and so on.
- Do not invent props, locations, or characters unless clearly implied; mark uncertain items as notes.
- Keep exact on-screen text verbatim.
- Treat `V.O.`, `O.S.`, and `PRE-LAP` as sound/visibility information, not just dialogue labels.
- For AI video generation, include visually useful details even when they are not traditional production breakdown categories.
