# Create Knowledge System

This command initializes a knowledge management system structure at the root of your working directory. This creates a self-contained knowledge base for organizing research, plans, handoffs, and other project documentation.

## Overview

The knowledge system provides a structured way to organize project knowledge:
- **research/** - Research documents and investigations
- **plans/** - Implementation plans and architectural decisions
- **handoffs/** - Session handoffs between agents
- **tickets/** - Ticket documentation and context
- **decisions/** - Architectural decision records (ADRs)
- **meetings/** - Meeting notes and discussions

## Process

### 1. Check for Existing Structure

First, check if a `knowledge/` directory already exists at the repository root. If it does, ask the user if they want to:
- Keep the existing structure
- Merge with new structure
- Replace entirely

### 2. Create Directory Structure

Create the following directory structure at the repository root:

```
knowledge/
├── research/          # Research documents and investigations
├── plans/             # Implementation plans and strategies
├── handoffs/          # Session handoffs between agents/developers
│   └── .gitkeep
├── tickets/           # Ticket documentation and context
│   └── .gitkeep
├── decisions/         # Architectural Decision Records (ADRs)
│   └── template.md
├── meetings/          # Meeting notes and discussions
│   └── .gitkeep
└── README.md          # Guide to using the knowledge system
```

### 3. Create Template Files

Create helpful template files:

#### `knowledge/README.md`
```markdown
# Knowledge System

This directory contains project knowledge organized for easy access by both humans and AI agents.

## Structure

- `research/` - Research documents, investigations, and explorations
- `plans/` - Implementation plans, strategies, and architectural designs
- `handoffs/` - Session handoffs for continuity between work sessions
- `tickets/` - Ticket documentation with additional context
- `decisions/` - Architectural Decision Records (ADRs)
- `meetings/` - Meeting notes and team discussions

## Naming Conventions

### Research Documents
Format: `YYYY-MM-DD-topic-description.md`
Example: `2025-10-01-api-rate-limiting-research.md`

### Implementation Plans
Format: `YYYY-MM-DD-TICKET-description.md`
Example: `2025-10-01-SOA-1234-api-gateway-plan.md`

### Handoffs
Format: `handoffs/TICKET/YYYY-MM-DD_HH-MM-SS_TICKET_description.md`
Example: `handoffs/SOA-1234/2025-10-01_14-30-00_SOA-1234_initial-implementation.md`

### Tickets
Format: `tickets/TICKET.md`
Example: `tickets/SOA-1234.md`

### Decisions
Format: `decisions/NNNN-decision-title.md`
Example: `decisions/0001-use-postgresql-for-storage.md`

## Best Practices

1. **Be Specific**: Use descriptive filenames that indicate content
2. **Date Everything**: Include dates in filenames for chronological tracking
3. **Link Liberally**: Reference related documents using relative paths
4. **Keep Updated**: Update documents as decisions evolve
5. **Use Frontmatter**: Include YAML frontmatter for metadata

## YAML Frontmatter Template

All documents should include frontmatter like:

\`\`\`yaml
---
date: YYYY-MM-DD HH:MM:SS TZ
author: Your Name
type: research|plan|handoff|decision|meeting
status: draft|in-progress|complete|superseded
tags: [tag1, tag2, tag3]
related:
  - path/to/related/document.md
---
\`\`\`

## Integration with AI Agents

This knowledge system is designed to be easily discovered and used by AI coding agents:
- Agents can search across all documents
- Structured naming helps agents find relevant context
- Frontmatter provides machine-readable metadata
- Clear organization reduces context switching
```

#### `knowledge/decisions/template.md`
```markdown
---
date: YYYY-MM-DD HH:MM:SS TZ
author: Your Name
status: proposed|accepted|deprecated|superseded
decision_number: NNNN
supersedes: []
superseded_by: []
tags: [architecture, technical]
---

# NNNN. [Decision Title]

## Status

[proposed | accepted | deprecated | superseded by [0005](0005-example.md)]

## Context

[Describe the context and problem statement. What forces are at play? What are the constraints?]

## Decision

[Describe the decision that was made. Use active voice: "We will..."]

## Consequences

### Positive
- [List positive consequences]

### Negative
- [List negative consequences or trade-offs]

### Neutral
- [List neutral consequences]

## Alternatives Considered

### Option 1: [Alternative Name]
- **Pros**: 
- **Cons**: 
- **Why not chosen**: 

### Option 2: [Alternative Name]
- **Pros**: 
- **Cons**: 
- **Why not chosen**: 

## References

- [Links to relevant documentation, RFCs, tickets, etc.]
```

### 4. Update .gitignore (Optional)

Ask the user if they want to exclude certain knowledge directories from git:

```gitignore
# Knowledge System - Exclude work-in-progress documents
knowledge/handoffs/
knowledge/.drafts/
```

**Note**: By default, we recommend committing the knowledge system to git for team collaboration. Only exclude directories if requested.

### 5. Create Initial Index

Create `knowledge/INDEX.md` that lists all documents:

```markdown
# Knowledge Index

Last updated: [Current Date]

## Recent Documents

### Research
- None yet

### Plans
- None yet

### Decisions
- [Template](decisions/template.md) - ADR template

### Handoffs
- None yet

---

*This index can be manually maintained or auto-generated using scripts*
```

## Confirmation

After creating the structure, display a summary:

```
✅ Knowledge system created at: knowledge/

Structure:
  knowledge/
    ├── research/
    ├── plans/
    ├── handoffs/
    ├── tickets/
    ├── decisions/
    │   └── template.md
    ├── meetings/
    ├── README.md
    └── INDEX.md

Next steps:
  1. Review knowledge/README.md for usage guidelines
  2. Create your first document in the appropriate directory
  3. Use knowledge/decisions/template.md for architectural decisions
  4. Consider adding to .gitignore if you want private documents

Commands:
  - Use /research_codebase to create research documents
  - Use /create_plan to create implementation plans
  - Use /create_handoff to create handoff documents
```

## Implementation Notes

- Create all directories even if empty (use .gitkeep files)
- Ensure all template files have proper YAML frontmatter
- Use the current date/time in any generated content
- Make paths relative to repository root
- Check write permissions before creating files
- Handle existing directories gracefully

---

## Appendix: Metadata Collection Reference

When creating documents with YAML frontmatter, collect metadata using these commands:
```bash
# Current date/time with timezone
date '+%Y-%m-%d %H:%M:%S %Z'

# Git commit hash
git rev-parse HEAD

# Current branch
git branch --show-current

# Repository name
basename "$(git rev-parse --show-toplevel)"

# Filename timestamp
date '+%Y-%m-%d_%H-%M-%S'
```

**Knowledge System Status:**
```bash
# List recent handoffs
ls -lt knowledge/handoffs/*/*.md 2>/dev/null | head -5

# List recent plans
ls -lt knowledge/plans/*.md 2>/dev/null | head -5

# List recent research
ls -lt knowledge/research/*.md 2>/dev/null | head -5
```
