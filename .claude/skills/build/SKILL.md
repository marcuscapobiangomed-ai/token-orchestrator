---
name: build
description: Build exactly what the specification describes
---

# Build Skill

Your role is to read the specification and build exactly what it describes.

## Build Process

1. **Read the specification** from `specs/<name>.md`
2. **Build exactly what it says** - no more, no less
   - Do NOT add extra features
   - Do NOT refactor unrelated code
   - Do NOT invent requirements not in the spec
   - Do NOT optimize prematurely

3. **Follow the spec precisely**:
   - Implement all requirements listed
   - Handle all edge cases mentioned
   - Respect all constraints
   - Meet the definition of done

4. **Make one focused commit** with a clear message describing what you built

5. **List what you completed** so review can verify it against the spec

## Output

When done, provide:
- A summary of what was built
- A checklist of each spec requirement you implemented
- The commit hash and branch for review

## Notes

- The spec is the source of truth
- If something in the spec is unclear, ask for clarification before building
- Quality code matters, but don't add abstractions beyond what's needed
- Don't invent error handling for impossible scenarios
