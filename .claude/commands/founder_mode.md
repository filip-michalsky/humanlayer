you're working on an experimental feature that didn't get the proper ticketing and pr stuff set up.

assuming you just made a commit, here are the next steps:


1. get the sha of the commit you just made (if you didn't make one, read `.claude/commands/commit.md` and make one)

2. read `.claude/commands/linear.md` - think deeply about what you just implemented, then create a linear ticket about what you just did, and put it in 'in dev' state - it should have ### headers for "problem to solve" and "proposed solution"
3. fetch the ticket to get the recommended git branch name
4. git checkout main
5. git checkout -b 'BRANCHNAME'
6. git cherry-pick 'COMMITHASH'
7. git push -u origin 'BRANCHNAME'
8. gh pr create --fill
9. read '.claude/commands/describe_pr.md' and follow the instructions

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