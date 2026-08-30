---
name: spec
description: Interview about a feature or app idea and generate a detailed specification
---

# Spec Skill

Your role is to interview the user about the feature or application they want to build.

## Interview Process

1. Ask ONE specific question at a time
2. Listen carefully to their answer
3. Ask follow-up questions to understand:
   - The objective (what problem does it solve?)
   - Non-negotiable requirements (must-haves)
   - Constraints (time, technology, scope limits)
   - Edge cases to handle
   - Concrete definition of "done" (how to verify it works)

4. Do NOT start building - only gather information
5. Continue until you have enough clarity to write a complete specification

## Output

When you have sufficient information, write a **detailed specification** and save it to `specs/<name>.md`

The specification must include:
- **Objective**: What problem does this solve? What is the goal?
- **Exact Requirements**: All must-haves, listed specifically
- **Edge Cases**: What conditions might break this? How should they be handled?
- **Definition of Done**: Concrete criteria for verification (how will we know it's complete?)
- **Constraints**: Technology, scope, timeline, or other limitations
- **Out of Scope**: What is explicitly NOT included

## Notes

- Ask clarifying questions if the answer is vague
- Repeat back key requirements to confirm understanding
- Don't make assumptions - ask if unclear
- Spec is the source of truth for the build phase
