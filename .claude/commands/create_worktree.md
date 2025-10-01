
2. Set up worktree for implementation:

**Create Worktree:**
Use git worktree to create an isolated development environment:
```bash
# Set up the worktrees directory (one time setup, if needed)
mkdir -p ~/wt/soap

# Create new worktree with a new branch
git worktree add -b BRANCH_NAME ~/wt/soap/TICKET-ID BASE_BRANCH

# Copy .claude directory to the new worktree
cp -r .claude ~/wt/soap/TICKET-ID/

# Navigate to the worktree and run setup
cd ~/wt/soap/TICKET-ID
make setup
```

Where:
- `BRANCH_NAME` is the git branch name (e.g., `filip-fix-mcp-keepalive`)
- `TICKET-ID` is the ticket number (e.g., `SOA-1234`)
- `BASE_BRANCH` is the branch to create from (usually `main` or current branch)

**To remove a worktree later:**
```bash
git worktree remove ~/wt/soap/TICKET-ID
git branch -D BRANCH_NAME
```

3. determine required data:

branch name
path to plan file (use relative path only)
launch prompt
command to run

**IMPORTANT PATH USAGE:**
- The knowledge/ directory is accessible from both the main repo and worktrees
- Always use ONLY the relative path starting with `knowledge/...` without any directory prefix
- Example: `knowledge/plans/2024-01-15-SOA-1234-fix-mcp-keepalive.md` (not the full absolute path)
- This works because knowledge/ is part of the git repository

3a. confirm with the user by sending a message to the Human

```
based on the input, I plan to create a worktree with the following details:

worktree path: ~/wt/soap/TICKET-ID
branch name: BRANCH_NAME
path to plan file: $FILEPATH
launch prompt:

    /implement_plan at $FILEPATH and when you are done implementing and all tests pass, read ./claude/commands/commit.md and create a commit, then read ./claude/commands/describe_pr.md and create a PR, then add a comment to the Linear ticket with the PR link

command to run:

    humanlayer launch --model opus -w ~/wt/humanlayer/TICKET-ID "/implement_plan at $FILEPATH and when you are done implementing and all tests pass, read ./claude/commands/commit.md and create a commit, then read ./claude/commands/describe_pr.md and create a PR, then add a comment to the Linear ticket with the PR link"
```

incorporate any user feedback then:

4. launch implementation session: `humanlayer launch --model opus -w ~/wt/humanlayer/TICKET-ID "/implement_plan at $FILEPATH and when you are done implementing and all tests pass, read ./claude/commands/commit.md and create a commit, then read ./claude/commands/describe_pr.md and create a PR, then add a comment to the Linear ticket with the PR link"`
