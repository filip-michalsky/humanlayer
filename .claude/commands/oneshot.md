1. use SlashCommand() to call /ralph_research with the given ticket number
2. after research completes, use SlashCommand() to call /oneshot_plan with the ticket number
3. inform the user that research and planning are complete, and provide the path to the plan file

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
