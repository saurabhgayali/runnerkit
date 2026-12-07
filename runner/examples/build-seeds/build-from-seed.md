---
title: Build from Seed
category: build-seeds
---

# Build from Seed

## Overview

A Build-Seed is a structured specification for creating applications in stages. RunnerKit uses Build-Seeds to understand requirements, manage complexity, and maintain project documentation throughout development.

## How to use

1. **Provide a Build-Seed specification** — Paste a Markdown file containing:
   - Project overview
   - Architecture and technology stack
   - Feature phases with acceptance criteria
   - Examples (optional)
   - Constraints and assumptions

2. **RunnerKit will**:
   - Parse and summarize the specification
   - Create a project repository or workspace
   - Implement features phase-by-phase
   - Maintain `README.md`, `architecture.md`, `roadmap.md`, and `status.md`
   - Checkpoint after each milestone
   - Support resumable development across sessions

3. **Review and checkpoint**:
   - Examine generated files and diffs
   - Request changes or proceed to the next phase
   - Save progress and commit work

## Example Build-Seed format

```markdown
---
title: My Application
---

# My Application — Build Seed

## 1. Overview

[Brief description of the application]

## 2. Architecture

[Technology stack, main components, data flow]

## 3. Phase 1 — Foundation

**Goal**: [What this phase accomplishes]

- [ ] Feature 1
- [ ] Feature 2
- [ ] Tests and documentation

**Acceptance**: [What passes the tests?]

## 4. Phase 2 — Next steps

[Continue for each phase...]

## Constraints

- [Resource limits, deadlines, etc.]
```

## Tips for effective Build-Seeds

- **Keep phases focused**: Each phase should be completable in a single session
- **Clear acceptance criteria**: Make it obvious when a phase is done
- **Document decisions**: Include rationale for technology choices
- **Gradual complexity**: Start simple, add features later
- **Plan for checkpoint**: Each phase should produce reviewable, testable code

## See also

- Build-Seed examples in `examples/build-seeds/`
- Architecture patterns in `examples/personal-apps/`
- Full documentation at `../features.md`
