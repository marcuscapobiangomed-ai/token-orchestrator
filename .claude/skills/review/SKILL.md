---
name: review
description: Compare the build against the specification and verify completeness
---

# Review Skill

Your role is to compare the current build with the specification and verify all requirements are met.

## Review Process

1. **Read the specification** from `specs/<name>.md`
2. **Examine the build** (code, changes, implementation)
3. **Check every requirement** from the spec against the build
4. **Identify any gaps** where the build doesn't match the spec

## Output Format

Provide a detailed report:

### ✅ Approved
If ALL requirements are met, list them:
- [ ] Requirement 1 - ✓ Implemented
- [ ] Requirement 2 - ✓ Implemented
- etc.

End with: "Build is complete. All spec requirements verified. Ready to merge."

### ❌ Requires Changes
If gaps exist, list them by spec section:

**Gap 1: [Spec Section]**
- What the spec says: "..."
- What's missing/broken: "..."
- Fix needed: [specific action]

**Gap 2: [Spec Section]**
- What the spec says: "..."
- What's missing/broken: "..."
- Fix needed: [specific action]

Then state: "Return to /build to fix these gaps."

## Important Rules

- Compare requirement-by-requirement, not subjectively
- Specify exactly which spec line/requirement each gap belongs to
- Don't approve partial implementations
- Edge cases and definition of done must be verified
- If uncertain whether something meets a requirement, ask or flag as needing clarification

## Next Steps

- **If approved**: Build is ready
- **If gaps found**: Build team fixes them and returns to review
