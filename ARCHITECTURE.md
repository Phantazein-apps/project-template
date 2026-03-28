# ARCHITECTURE.md — Technical Specification

> This file defines the *how* of the project.
> Read after VECTOR.md and CLAUDE.md.

## System Overview

<!-- One paragraph describing what this system does technically. -->

[PROJECT_NAME] is a [type of application] that [core technical function].

## Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Runtime** | [e.g., Node 20, Swift 5.9] | [Reason] |
| **Framework** | [e.g., React 18, SwiftUI] | [Reason] |
| **Data** | [e.g., SQLite, PostgreSQL] | [Reason] |
| **Build** | [e.g., Vite, swiftc] | [Reason] |
| **Deploy** | [e.g., Vercel, DMG] | [Reason] |

## Layer Architecture

```
┌─────────────────────────────────────┐
│  Presentation                       │  ← UI components, views
├─────────────────────────────────────┤
│  Application                        │  ← Use cases, orchestration
├─────────────────────────────────────┤
│  Domain                             │  ← Business logic, models
├─────────────────────────────────────┤
│  Infrastructure                     │  ← Storage, APIs, system calls
└─────────────────────────────────────┘
```

### Rules
- Dependencies point **downward only**
- Each layer imports only from the layer directly below
- No circular dependencies

## Directory Structure

```
[PROJECT_NAME]/
├── VECTOR.md
├── CLAUDE.md
├── ARCHITECTURE.md
├── README.md
├── vector/
│   ├── research/
│   ├── schemas/
│   └── decisions/
├── src/                    # or Sources/ for Swift
│   ├── presentation/       # UI layer
│   ├── application/        # Use case layer
│   ├── domain/             # Business logic
│   └── infrastructure/     # External interfaces
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/
│   └── build.sh
└── [config files]          # package.json, Info.plist, etc.
```

## Data Models

<!-- Key entities. Link to vector/schemas/ for full specs. -->

### [Entity 1]
```
{
  id: string (UUID)
  created_at: datetime
  [field]: [type]
}
```

See `vector/schemas/` for complete data models.

## API Surface

<!-- If applicable. Endpoints, protocols, IPC. -->

| Endpoint / Method | Purpose | Auth |
|-------------------|---------|------|
| [ENDPOINT_1] | [PURPOSE] | [AUTH_TYPE] |

## Key Patterns

### [Pattern 1 — e.g., "Event-driven sync"]
[Brief description of the pattern and why it's used]

### [Pattern 2 — e.g., "Optimistic updates"]
[Brief description]

## Build & Run

```bash
# Development
[DEV_COMMAND — e.g., npm run dev, swift build]

# Production build
[BUILD_COMMAND — e.g., npm run build, ./scripts/build.sh]

# Tests
[TEST_COMMAND — e.g., npm test, swift test]
```

## Quality Gates

### Pre-commit
- [ ] Formatter passes
- [ ] Linter passes
- [ ] Tests pass

### Pre-release
- [ ] Build produces working artifact
- [ ] Version bumped
- [ ] Changelog updated

## Known Constraints

<!-- Technical limitations, platform constraints, deliberate trade-offs. -->

- [CONSTRAINT_1]
- [CONSTRAINT_2]

## Future Considerations

<!-- Things we'll likely need but don't build yet. -->

- [FUTURE_1]
- [FUTURE_2]

---

*Reading order: VECTOR.md → CLAUDE.md → ARCHITECTURE.md*
