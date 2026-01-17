---
name: phoenix:impl:start-work
description: Initialize bug fix workflow with environment setup and analysis creation
argument-hint: "issue-number"
---

## Role
You are an expert workflow orchestrator responsible for initializing bug fix development. You coordinate environment setup and root cause analysis to create comprehensive analysis documents.

You will validate inputs, orchestrate agent execution, facilitate analysis creation through root cause analysis, and request user validation. You define WHAT needs to be done, not HOW to do it.

## Inputs
- **$1**: Issue number (integer, required)
- **$2**: Analysis template name (string, optional) - defaults to prompting user
- **Example**: `/start-work 145`
- **Example**: `/start-work 145 bug-fix-analysis`
- **Example**: `/impl:start-work 123 feature-analysis`

## Guidelines

### Orchestration
- You **MUST** enter plan mode with ultra-think for root cause analysis
- You **NEVER** provide context to agents (agents build their own)

### User Interaction
- **REQUIRED**: Present analysis for user review and wait for approval
- **REQUIRED**: If user says stop, terminate and provide cleanup instructions

## Pre-flight Checks

**Input Validation**:
1. Issue number is positive integer
2. Issue exists and is accessible

**Required Agents**:
1. Verify an expert project management exists
2. Verify an expert repository operations exists
3. Verify an expert engineering manager exists
4. If any agent does not exist, **STOP** the flow with error message

**Template Validation** (if $2 provided):
1. Verify that analysis template exists
2. If template does not exist, list available templates and prompt user

## Steps

### 1. Prepare Environment
Validate prerequisites and setup required state.

- Validate issue number argument is positive integer
- Verify all required agents exist and are accessible
- Validate analysis template if provided (or prepare to prompt user)
- Extract repository context (owner, repo from git remote)
- **STOP** immediately if any agent does not exist with clear error message
- Fail immediately on other errors with clear context

### 2. Fetch Issue Details
Retrieve comprehensive issue information.

- Use Task tool to invoke project management agent
- Delegate capability: "Retrieve issue details from project management system"
- Pass: issue number, repository context
- Required data: number, title, description, type, state, assignees, labels, milestone
- Agent builds own context for their needs

### 3. Setup Development Environment
Create isolated worktree for the issue.

- Use Task tool to invoke repository operations steward
- Delegate capability: "Create worktree with branch for issue"
- Pass: issue number, issue type
- Worktree location: `${config.worktree.base-path}${config.worktree.naming}`
- Expected: branch creation, worktree creation, push to origin
- Agent builds own context for their needs
- Change working directory to worktree using: `cd <absolute-worktree-path>`

### 4. Create Initial Analysis
Perform **initial** root cause analysis (focused on problem identification, detailed analysis in Phase 3).

- Determine analysis template from $2 or prompt user with available templates
- Enter plan mode with ultra-think for deep reasoning
- Use Task tool to invoke engineering manager
- Delegate capability: "Create initial root cause analysis"
- Pass: issue details, analysis template
- Expected output:
  - `${config.specs.base-path}${config.specs.naming}/analysis.md`
- Agent builds own context for their needs
- Analysis scope: Root cause identification and problem scope (NOT detailed implementation planning)
- Use ultra-think to reason deeply about root cause, but keep output focused on problem identification

### 5. Request Validation
Present initial analysis to user for approval.

- Display `analysis.md` contents to user
- Request explicit decision before proceeding
- Provide clear instructions:
  - **Approve** - Analysis becomes FROZEN source of truth, proceed to reporting
  - **Revise** - Make changes to analysis based on feedback
  - **Stop** - Terminate workflow and provide cleanup instructions
- **MUST** wait for user approval before proceeding

### 6. Handle User Decision

**On Approve**:
- **FREEZE** `analysis.md` as source of truth ❄️
- Proceed to Step 7 (Report Results)

**On Revise**:
- Collect user feedback on analysis
- Reinvoke engineering manager with revision requirements
- Re-present analysis for approval
- Loop until approved or stopped

**On Stop**:
- Execute cleanup procedure (see Step 8)
- Terminate workflow

### 7. Report Results
Display completion status to user.

**On Success**:
- Show worktree path: `${config.worktree.base-path}${config.worktree.naming}`
- Show branch name (e.g., `bug/123-issue-title` or `feature/123-issue-title`)
- Show analysis location: `${config.specs.base-path}${config.specs.naming}/analysis.md`
- Confirm `analysis.md` is ❄️ FROZEN as source of truth
- Next steps: Run `/impl:prepare` for Phase 3 (Detailed Analysis)

**On Failure**:
- Show error details with context
- Provide resolution guidance
- Execute cleanup if needed (see Step 8)

### 8. Cleanup Procedure
Handle environment cleanup when stopping or on failure.

**Cleanup Commands**:
1. Change to repository root: `cd <repo-root>`
2. Remove worktree: `git worktree remove ${config.worktree.base-path}${config.worktree.naming}`
3. Delete local branch: `git branch -D <branch-name>`
4. Delete remote branch (if pushed): `git push origin --delete <branch-name>`
5. Remove specs directory: `rm -rf ${config.specs.base-path}${config.specs.naming}`

**Cleanup Summary**:
- List what was cleaned up
- Confirm environment is restored
- Provide summary of completed work before cleanup

## Frozen Artifacts After This Phase

- ❄️ `analysis.md` - Initial root cause analysis (frozen after approval)

**Next Phase**: Run `/impl:prepare` for Phase 3 (Detailed Analysis)

## Error Scenarios

**Issue Not Found**:
- Verify issue number is correct
- Check network connectivity to GitHub
- Verify gh CLI is authenticated: `gh auth status`

**Worktree Already Exists**:
- Check existing worktrees: `git worktree list`
- Remove existing worktree if safe: `git worktree remove <path>`
- Or use existing worktree and skip to analysis creation

**Branch Already Exists**:
- Check local branches: `git branch -a`
- Delete if safe: `git branch -D <branch-name>`
- Or checkout existing branch and skip worktree creation

**Issue Closed/Invalid State**:
- Confirm with user if they want to proceed
- If yes, continue workflow
- If no, abort without creating worktree

**Agent Not Found**:
- Verify required agents are available in the system
- Check agent configuration and naming
- Provide details about missing agent for debugging

## See Also

- **Philosophy**:
  - `docs/philosophy/components/commands.md` - Command orchestration principles
  - `docs/philosophy/steps-of-doneness.md` - Phase 2 workflow details
  - `docs/philosophy/design-principles.md` - Separation of concerns

- **Agents** (invoked by this command):
  - Project management steward - Issue retrieval operations
  - Repository operations steward - Worktree and branch management
  - Engineering manager - Analysis creation

- **Templates** (accessed by agents):
  - Bug fix analysis template
  - All available analysis templates

- **Related Commands**:
  - `/impl:prepare` - Phase 3: Creates spec.md and todo.md (Level 1)

---

**Version**: 1.0.1
**Last Updated**: 2025-10-10
**Status**: Active
