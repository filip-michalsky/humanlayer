## PART I - IF A TICKET IS MENTIONED

0c. use `linear` cli to fetch the selected item into knowledge with the ticket number - ./knowledge/tickets/SOA-xxxx.md
0d. read the ticket and all comments to understand the implementation plan and any concerns

## PART I - IF NO TICKET IS MENTIOND

0.  read .claude/commands/linear.md
0a. fetch the top 10 priority items from linear in status "ready for dev" using the MCP tools, noting all items in the `links` section
0b. select the highest priority SMALL or XS issue from the list (if no SMALL or XS issues exist, EXIT IMMEDIATELY and inform the user)
0c. use `linear` cli to fetch the selected item into knowledge with the ticket number - ./knowledge/tickets/SOA-xxxx.md
0d. read the ticket and all comments to understand the implementation plan and any concerns

## PART II - NEXT STEPS

think deeply

1. move the item to "in dev" using the MCP tools
1a. identify the linked implementation plan document from the `links` section
1b. if no plan exists, move the ticket back to "ready for spec" and EXIT with an explanation

think deeply about the implementation

2. set up worktree for implementation:
2a. read `hack/create_worktree.sh` and create a new worktree with the Linear branch name: `./hack/create_worktree.sh SOA-XXXX BRANCH_NAME`
2b. instruct the user to:
   - cd ~/wt/humanlayer/SOA-XXXX
   - Open Claude Code in that directory
   - Use /model to select claude-opus-4-20250514
   - Run: /implement_plan and when you are done implementing and all tests pass, read .claude/commands/commit.md and create a commit, then read .claude/commands/describe_pr.md and create a PR, then add a comment to the Linear ticket with the PR link

think deeply, use TodoWrite to track your tasks. When fetching from linear, get the top 10 items by priority but only work on ONE item - specifically the highest priority SMALL or XS sized issue.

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
