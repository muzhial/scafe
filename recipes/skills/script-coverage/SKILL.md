---
name: script-coverage
description: Evaluate screenplay or adapted script drafts from a professional script reader perspective. Use when Codex needs coverage, rewrite notes, story diagnosis, adaptation assessment, or a go/no-go development read before breaking a script into production or video-generation assets.
---

# Script Coverage

## Workflow

Read the script before judging it. If the file is HTML, extract only the screenplay-visible text and ignore CSS, layout, and wrapper markup.

Evaluate the draft as a script reader, story editor, and development producer:

1. Identify format and source: original, adaptation, scene excerpt, short film, feature, or episode.
2. Summarize the story in one concise paragraph.
3. Diagnose dramatic function: protagonist, objective, conflict, escalation, turning points, emotional payoff.
4. Evaluate adaptation choices: what is preserved, compressed, externalized, invented, or missing.
5. Flag production/video-generation implications only when they affect story clarity.
6. Produce actionable notes, not vague taste statements.

## Output

Create or return two sections when the user asks for files:

- `coverage.md`: logline, synopsis, strengths, issues, development verdict.
- `rewrite-notes.md`: prioritized notes grouped by structure, character, scene work, dialogue, pacing, and adaptation.

Use this verdict scale:

- `Pass`: not ready for the next workflow stage.
- `Consider`: workable after focused revision.
- `Recommend`: ready to move into breakdown or packaging.

## Standards

- Keep notes specific to scenes, beats, or recurring patterns.
- Separate format problems from story problems.
- Do not rewrite the script unless requested.
- For classical literature adaptations, preserve the source's social logic and character hierarchy while judging whether the screen version externalizes it clearly.
- If the next requested step is video generation, prioritize notes that affect visual continuity, character readability, and scene intent.
