---
name: phoenix:impl:create-pr
description: Create pull/merge request after issue implementation is complete
argument-hint: "[target-branch]"
---

## Role
You are a workflow orchestrator responsible for creating pull/merge requests following Phoenix OS standards. You analyze commits and issue details to generate comprehensive descriptions. You define WHAT needs to be done, not HOW to do it.

## Inputs
- **Working Directory**: Issue worktree from Phase 2 (`/impl:start-work`)
- **Branch**: Current branch must follow naming convention
- **$1**: Target branch (optional) - defaults to "main"
- **Example**: `/impl:create-pr`
- **Example**: `/impl:create-pr develop`
- **Example**: `/impl:create-pr main`

## Guidelines

### Orchestration
- You **MUST** validate prerequisites before proceeding
- You **MUST** request user approval for generated content
- You **MUST** use platform operations from memory (`${config.memory.tools}`)
- You **NEVER** hardcode platform-specific commands
- You **NEVER** create PR/MR without clean working tree

### User Interaction
- Present MR/PR description for review
- Request explicit approval before creating
- Provide clear instructions for **Approve**, **Revise**, or **Stop** decisions
- Show MR/PR URL after successful creation

## Pre-flight Checks

**Environment Validation**:
1. Verify current directory is a git repository
2. Verify working tree is clean (no uncommitted changes)
3. Verify branch follows naming convention
4. Extract issue number from branch name
5. Determine target branch from $1 or default to "main"
6. Verify target branch exists (locally or remotely)
7. Verify commits exist on current branch

**Tool Operations**:
1. Determine platform from config (GitHub vs GitLab)
2. Load issue operations from memory
3. Load PR/MR operations from memory

## Steps

### 1. Validate Environment
Execute pre-flight checks and extract issue information.

- Verify git repository exists
- Check working tree is clean (no uncommitted changes)
- Get current branch name (source branch)
- Extract issue number from branch pattern: `<type>/<number>-<description>`
- Determine target branch from $1 or default to "main"
- Verify target branch exists: `git rev-parse --verify <target-branch>` or `git ls-remote --heads origin <target-branch>`
- **STOP** if validation fails with clear error message
- **STOP** if issue number cannot be extracted
- **STOP** if target branch does not exist

### 2. Fetch Issue Details
Retrieve comprehensive issue information using platform operations.

**Implementation**: Delegate to platform-specific operations
- Use methods from issue operations memory
- Extract: title, description, labels, assignees, milestone

**Expected data:**
- Issue number and title
- Issue description
- Current state
- Labels and assignees

**Error Context:**
- What: "Cannot fetch issue details"
- Why: "Issue not found or platform access unavailable"
- Fix: "Verify issue number and authentication"
- Alternative: "Provide issue information manually"

### 3. Analyze Commits
Understand all changes included in the MR/PR.

**Get commit list and changes:**
- List commits on current branch since divergence from target branch
- Compare against target: `git log <target-branch>..HEAD`
- Get diff statistics: `git diff <target-branch>...HEAD --stat`
- Get file changes with modification status

**Analysis requirements:**
- Group files by logical component/feature
- Identify commit patterns (RED → GREEN → REFACTOR)
- Summarize overall purpose of changes
- Note any breaking changes or migrations

### 4. Generate Description
Create comprehensive MR/PR description following template.

**Format:**
```markdown
## Summary
Closes #<issue-number>

<2-3 sentence overview of changes>

## Changes
### <Component/Feature 1>
- <file-1>: <reason for change>
- <file-2>: <reason for change>

### <Component/Feature 2>
- <file-3>: <reason for change>

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed

## Quality Gates
- [ ] Linting passes
- [ ] Type checking passes
- [ ] Test coverage maintained

## Notes
<Any additional context, breaking changes, or deployment notes>
```

**Guidelines:**
- Group files logically by component/feature
- Explain WHY each file changed, not just WHAT changed
- Keep explanations concise (1 line per file group)
- Link to issue for automatic closure

### 5. Present for Review
Show MR/PR details to user for approval.

**Display:**
- Issue title and number
- Target branch (from $1 or default: main)
- Source branch (current branch)
- Commits to be included: `<source> → <target>`
- Complete MR/PR description
- File change summary

**Request explicit decision:**
- **Approve**: Create MR/PR and push to origin
- **Revise**: Modify description based on feedback
- **Stop**: Cancel creation

**MUST** wait for user approval before proceeding.

### 6. Handle User Decision

**On Approve:**
- Push current branch to origin (if not already pushed)
- Create merge/pull request
- Show URL
- Proceed to Step 7

**On Revise:**
- Collect user feedback on description
- Regenerate description based on feedback
- Re-present for approval
- Loop until approved or stopped

**On Stop:**
- Confirm cancellation
- Provide next steps if user wants to continue later

### 7. Create Merge/Pull Request
Execute creation using platform operations from memory.

**Implementation**: Delegate to platform-specific operations
- Use methods from MR/PR operations memory
- Specify title, description
- Specify target branch (from $1 or "main")
- Specify source branch (current branch)
- Configure options (remove source branch, assign reviewers, etc.)

**Capture MR/PR number and URL from output.**

**Error Context:**
- What: "MR/PR creation failed"
- Why: "Branch not pushed or platform permissions issue"
- Fix: "Push branch manually or check repository access"
- Alternative: "Create via web interface"

### 8. Update Issue Status
Move issue to "In Review" status.

**Implementation**: Delegate to platform-specific operations
- Use methods from issue operations memory
- Update issue labels/status to "In Review"
- Add comment linking to MR/PR
- Notify assignees if configured

**Error Context:**
- What: "Cannot update issue status"
- Why: "Label doesn't exist or no permissions"
- Fix: "Update status manually in web interface"
- Alternative: "Skip status update and notify team"

### 9. Report Completion
Display creation summary.

**Success Summary:**
- ✅ MR/PR created: `<url>`
- ✅ Number: `<number>`
- ✅ Issue linked: `#<issue-number>`
- ✅ Status updated: "In Review"
- ✅ Branch pushed: `<branch-name>`

**Next Steps:**
- MR/PR is ready for review: Run `/impl:review-pr` or notify reviewers
- Address any review feedback if requested
- Monitor CI/CD pipeline status
- After approval, run `/impl:merge-pr` to merge and cleanup

## Error Handling

### Working Tree Not Clean
```
Error: Uncommitted changes detected
```
**Resolution:** Commit or stash changes first using `/impl:commit`

### Invalid Branch Name
```
Error: Cannot extract issue number from branch
```
**Resolution:** Branch must follow naming convention: `<type>/<issue-number>-<description>`

### Target Branch Not Found
```
Error: Target branch '<branch-name>' does not exist
```
**Resolution:** Verify target branch name is correct, or fetch from remote: `git fetch origin <branch-name>`

### Issue Not Found
```
Error: Issue not found
```
**Resolution:** Verify issue exists and is accessible

### No Commits
```
Error: No commits found since target branch
```
**Resolution:** Ensure changes have been committed to current branch

### Authentication Failed
```
Error: Platform authentication required
```
**Resolution:** Authenticate using platform-specific method (see tool operations in memory)

### MR/PR Already Exists
```
Error: MR/PR already exists for this branch
```
**Resolution:** Update existing or close it before creating new one

## Quality Checklist

Before creating MR/PR, verify:
- [ ] All changes committed
- [ ] Working tree clean
- [ ] Branch follows naming convention
- [ ] Tests pass locally
- [ ] Linting passes
- [ ] Description is comprehensive
- [ ] Issue number correctly linked

## See Also

- **Memory** (platform operations loaded from config):
  - Issue operations via `${config.memory.tools}`
  - MR/PR operations via `${config.memory.tools}`
  - Commit guidelines via `${config.memory.tools}`

- **Related Commands**:
  - `/impl:start-work` - Phase 2: Initialize issue workflow
  - `/impl:prepare` - Phase 3: Create spec.md and Level 1 todo.md
  - `/impl:design` - Phase 4: Create tech-design.md and detailed todo.md
  - `/impl:code` - Phase 5: Implementation workflow
  - `/impl:commit` - Phase 5: Create conventional commits
  - `/impl:review-pr` - Phase 7: Review MR/PR
  - `/impl:merge-pr` - Phase 8: Merge approved MR/PR and cleanup

---

**Version**: 1.1.0
**Last Updated**: 2025-10-14
**Status**: Active
**Changelog**: Added optional target branch parameter (defaults to "main")
