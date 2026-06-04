---
name: continuity-qc
description: Review AI film generation plans, shot prompts, or generated clip notes for continuity and production risks. Use when Codex needs to check character consistency, wardrobe, props, lighting, geography, screen direction, audio, readable text, model failure risks, or edit readiness before generation or final assembly.
---

# Continuity QC

## Workflow

Review continuity before expensive generation and again after selecting takes. Compare against the screenplay, scene breakdown, shot list, and visual bible.

Check these areas:

1. Character identity: face, age, hair, costume, posture, voice, and behavior.
2. Wardrobe and props: recurring objects, placement, damage, hand ownership, and orientation.
3. Location geography: entrances, eyelines, screen direction, time of day, and lighting source.
4. Action continuity: start/end positions, gestures, emotional state, and transitions.
5. Audio and dialogue: speaker identity, off-screen logic, room tone, and sync risk.
6. Readable text: exact wording, language, spelling, and whether text must be legible.
7. Model risk: too many characters, long continuous actions, ambiguous references, forbidden likenesses, or unstable physics.

## Output

Create or return `continuity-report.md` with:

- `Blocking Issues`: must fix before generation or edit.
- `High Risk`: likely to cause failed takes or expensive regeneration.
- `Medium Risk`: manageable with prompt changes or extra references.
- `Pass`: items that are ready.
- `Recommended Fixes`: concrete prompt, shot list, or bible edits.

## Standards

- Give file/shot IDs whenever available.
- Prefer actionable fixes over general warnings.
- Do not mark a risk as blocking unless it would materially break continuity, rights, or generation feasibility.
- For generated clips, distinguish prompt failure from editorial mismatch.
