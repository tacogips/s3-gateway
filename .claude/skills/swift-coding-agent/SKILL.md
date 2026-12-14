---
name: swift-coding-agent
description: Use when implementing, refactoring, reviewing, or maintaining Swift code in this SwiftPM project. Enforces SwiftLint execution when available, splits Swift files over 1000 lines by responsibility, and guides maintainable Swift design using local package conventions, tests, and Swift idioms.
---

# Swift Coding Agent

Respect existing SwiftPM targets and public APIs. Use value types for data, enums for closed domains and injectable boundaries for clocks, I/O and external processes. Avoid force unwraps and silent failures.

## Splitting 1000+ Line Files

Treat any non-generated Swift file over 1000 lines as a refactoring target.
Split by meaningful responsibility:

- One primary type per file when practical.
- Related small types grouped by responsibility.
- Substantial protocol conformances in named extension files.
- Separate UI composition, state, domain logic, persistence, networking,
  parsing, and test fixtures when they have distinct reasons to change.

Preserve access control where possible. Prefer keeping encapsulation strong over
widening access after a move.
