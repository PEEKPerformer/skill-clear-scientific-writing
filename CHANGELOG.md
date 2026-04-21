# Changelog

## v1.4.1 — 2026-04-21

### Promoted operating instruction to SKILL.md
- The operating-instruction blockquote added to CRAFT.md in v1.4.0 is important enough to load on every skill invocation, not just when CRAFT.md is pulled as a reference.
- Added to the top of SKILL.md immediately after the one-line problem statement; reference files remain unchanged.

## v1.4.0 — 2026-04-21

### New section in CRAFT.md: "The operating instruction"
- Adds a compressed, generalized directive at the top of CRAFT.md capturing the core process: reject first draft, reach for a less-probable version, test it against reality, keep only if both improbable AND true.
- Names the specific failure mode introduced by the earlier "push past probable" framing: improbable-and-wrong — the clever answer that doesn't survive contact with the task.
- Written so the instruction stands alone; the rest of CRAFT.md serves as elaboration.
- Applies beyond scientific writing to any weighted task: code, analysis, recommendations.

## v1.3.0 — 2026-03-16

### Broadened trigger
- Skill now fires on all scientific writing tasks, not just explicit editing requests
- Triggers on drafting, writing paragraphs, composing sections, figure captions, grant proposals, thesis chapters, and any scientific text provided for feedback

### New reference: CRAFT.md
- Addresses the gap between clean writing and great writing
- Names the core LLM failure mode: defaulting to the most probable (average) phrasing
- 11 paired examples showing LLM default vs. published sentences from Adamson group papers
- Guidance for both editing others' work and writing from scratch

### New reference: ADAMSON_VOICE.md
- Voice calibration section: sentence structure, verb choices, hedging defaults, handling novelty, analogies, openings
- Only loads when writing/drafting for the Adamson group, not when editing others' work
- 60+ passages from 15 pre-2023 publications organized into 12 categories:
  - Opening Moves
  - The Reframe (turning limitations into mechanisms)
  - Blunt Conclusions
  - Control Experiments in Few Words
  - Mechanism Sentences
  - Physical Analogies
  - Specificity Over Adjectives
  - Honesty About Scope and Difficulty
  - Listing What's Absent
  - Historical Positioning
  - Stating Assumptions Cleanly
  - Unexpected Results
- Sources: ACS Nano 2013, JACS 2012, Small 2014, Macromolecules 2015, Carbon 2015, I&EC Research 2016, Adv. Mater. 2017, Adv. Funct. Mater. 2017, Langmuir 2019, Carbon 2019, JCIS 2020, ACS AMI 2020, Scientific Reports 2020, Carbon 2020, Carbon Trends 2022

### Reference file loading
- All reference files now load by default before writing or editing
- Explicit instruction: only omit a file if the task clearly doesn't involve that domain

### Fixes
- Added missing `name` field to SKILL.md frontmatter
- Synced version across plugin.json, marketplace.json, and .skill package

## v1.0.0 — 2025-12-29

- Initial release with 7 reference files covering content problems, language problems, structural problems, citation problems, formulas, false good writing, and self-diagnosis
