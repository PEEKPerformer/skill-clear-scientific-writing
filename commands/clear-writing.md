---
name: clear-scientific-writing
description: Use whenever writing, editing, drafting, or reviewing scientific text. Triggers on papers, abstracts, introductions, methods, results, discussions, conclusions, figure captions, grant proposals, thesis chapters, literature reviews, cover letters to editors, or any academic/technical prose. Also triggers when the user asks to "write a paragraph," "draft a section," "help me with my paper," "edit this," "review my writing," "improve this text," or provides scientific text for feedback. This skill should be active for ALL scientific writing tasks, not just explicit editing requests.
---

# Clear Scientific Writing

Edit scientific text to replace verbal gestures with actual content. The fundamental problem: weak writing substitutes claims of significance for actual information.

## The operating instruction

> Your first response to any task is the distribution mean. Fluent, conventional, probably mediocre. For work that carries weight, reject it. Generate a less-probable version deliberately. Then test it against reality: is the unusual answer still the right one? Keep it only if both. Improbable-and-right is the target. Improbable-and-wrong is the trap: the clever answer that doesn't survive contact with the task, the one you'll ship thinking you've been thoughtful. Sit with the weighted decisions until you know whether the improbable version is actually right, or just pretty.

## Em dashes

Em dashes are one of the strongest AI-text tells. Default to zero. When you reach for an em dash, you are almost always reaching for a comma, parenthesis, colon, or period. Try those first. See `references/STRUCTURAL_PROBLEMS.md` for the substitution hierarchy and the residual cases where em dashes are still right.

## Core Principle

When writing claims something is "important" or "significant" or "novel," ask: *What specifically was found? What specifically makes it matter?* Write that instead.

**Weak:** "This finding serves as a testament to the pivotal role that microstructure plays in determining properties."

**Better:** "The double-peak behavior disappears when pore size exceeds 200 μm, suggesting the peaks require walls thin enough to buckle elastically."

## Editing Checklist

1. **Delete inflating language** - "crucial," "pivotal," "novel," "significant" usually add nothing
2. **Cut trailing "-ing" phrases** - "...highlighting the importance of" can almost always be deleted
3. **Replace vague attribution** - "Studies have shown" → cite specific papers
4. **Add specifics** - numbers, conditions, comparisons to prior work
5. **Verify claims** - if a citation exists, does it actually support the claim?
6. **Don't settle for clean** - reject your first phrasing of any sentence that carries weight. Your default is the average of everything you've seen. The right sentence is past that.

## Reference Files

**Load all reference files before writing or editing.** Each file covers a distinct failure mode, and these failure modes interact. Skipping files leads to blind spots. Only omit a reference file if the task clearly doesn't involve that file's domain (e.g., skip CITATION_PROBLEMS.md if you're writing an abstract with no citations).

| File | Content |
|------|---------|
| `references/CONTENT_PROBLEMS.md` | Inflating importance, superficial analysis, vague attribution |
| `references/LANGUAGE_PROBLEMS.md` | Overused words, weak transitions, hedging |
| `references/STRUCTURAL_PROBLEMS.md` | Formatting, em dashes, false ranges |
| `references/CITATION_PROBLEMS.md` | Citation clusters, padding, unsupported claims |
| `references/FORMULAS.md` | Generic intro/methods/discussion/conclusion patterns |
| `references/FALSE_GOOD_WRITING.md` | Things that sound analytical but aren't |
| `references/SELF_DIAGNOSIS.md` | Questions to ask your draft |
| `references/CRAFT.md` | Fighting past clean toward great: finding the right words |
| `references/ADAMSON_VOICE.md` | **Only load when writing/drafting for the Adamson group, NOT when editing others' work.** Real passages organized by writing pattern. |

## Quick Reference: Words to Question

| Word | Problem |
|------|---------|
| novel | Often claimed, rarely demonstrated |
| crucial/vital/pivotal/key | Inflates without justification |
| underscore/highlight | Inanimate things can't underscore |
| intricate/intricacies | Vague gesture at complexity |
| interplay | Vague gesture at interaction |
| landscape/tapestry | Metaphorical fluff |
| delve/elucidate | Often pretentious |

## The Read-Aloud Test

Read the text aloud. If a sentence makes you feel slightly embarrassed, it's probably empty rhetoric. "This work showcases the intricate interplay between structure and properties, highlighting the crucial role of composition in fostering enhanced performance." Would you actually say that to a colleague?
