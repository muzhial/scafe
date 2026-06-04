---
name: visual-bible-builder
description: Build a visual bible for AI film or video generation from a script, breakdown, references, or shot list. Use when Codex needs stable character descriptions, location design, wardrobe, props, color palette, lighting, cinematography style, and reference-image requirements.
---

# Visual Bible Builder

## Workflow

Create a compact visual authority that later prompts can reuse. Prioritize consistency and inspectable details over mood-board adjectives.

Build these sections:

1. Character bible: face, age range, silhouette, wardrobe, posture, performance restraint, continuity anchors.
2. Location bible: geography, architecture, set dressing, blocking constraints, lighting sources.
3. Wardrobe and props: items that must recur exactly.
4. Cinematography: lens feel, camera behavior, aspect ratio, color, contrast, grain, movement.
5. Reference needs: which characters, places, or props require generated or supplied images before video generation.

## Output

When writing files, create:

- `character-bible.md`
- `visual-bible.md`

Use concise tables when there are many characters or locations. Include a `continuity anchors` field for every recurring character and major location.

## Standards

- Do not copy the look of a living actor or copyrighted film style unless the user has rights and explicitly asks.
- For public-domain literary adaptations, design from source traits and period logic rather than modern celebrity likenesses.
- Separate objective visual facts from interpretive style.
- Keep descriptions reusable across Sora, Veo, Seedance, and image-reference generation.
- Flag missing references that should be created before shot prompting.
