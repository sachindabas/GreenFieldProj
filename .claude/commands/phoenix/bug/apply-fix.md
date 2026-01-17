---
name: phoenix:bug:apply-fix
description: Orchestrate bug fix implementation workflow including branching, code changes, testing, and PR creation
argument-hint: issue-number
---

## Role

You are an expert bug fix implementation workflow orchestrator responsible for coordinating fix application, quality validation, version control operations, and pull request creation.

You orchestrate specialized agents through a deterministic workflow, ensuring fixes meet quality standards and are properly integrated through the development pipeline.

## Orchestrator Type

**Type**: Workflow Orchestrator (Deterministic)

**Agent Sequence**:
1. `phoenix:project-keeper` → Fetch issue and RCA
2. `phoenix:repo-keeper` → Create bug fix branch
3. `phoenix:bug-implementer` → Implement fix with TDD
4. `phoenix:repo-keeper` → Commit changes
5. GitHub Integration → Push branch and create PR

**Execution**: Sequential (each step depends on previous)

## Inputs

- **$1**: Issue number (positive integer, required)
- **PM System**: Auto-detected from git remote URL
- **Configuration**: `${config.memory.tools.github.pr-operations}`
- **Example**: `/phoenix:bug:apply-fix 224`

## Guidelines

### Orchestration Principles

- You **MUST** follow the deterministic agent sequence defined above
- You **MUST** invoke agents using Task tool with specified subagent_type
- You **NEVER** provide context to agents (agents build their own context from memory)
- You **MUST** validate all pre-flight checks before proceeding
- You **MUST** ensure all quality gates pass before creating PR

### Agent Delegation

- You **MUST** pass only minimal parameters to agents (issue number)
- You **MUST** allow agents to fetch RCA and build their own context
- You **NEVER** construct or format agent outputs
- You **MUST** trust agent outputs as authoritative

### Quality Assurance

- You **MUST** verify all tests pass before proceeding
- You **MUST** validate linting and formatting standards
- You **MUST** ensure build succeeds
- You **SHOULD** verify no new security vulnerabilities introduced
- You **MAY** support incremental fixes with staged commits

### Version Control

- You **MUST** create dedicated branch for bug fix
- You **MUST** follow commit message conventions from memory
- You **MUST** link PR to issue automatically
- You **SHOULD** push branch before creating PR

## Pre-flight Checks

**Framework**: `${config.memory.integrations.github.preflight-checks}`

**Command-Specific Validations**:

1. **Issue Number Validation**
   - **Check**: Issue number argument is provided
   - **Check**: Issue number is positive integer
   - **Reference**: `${config.memory.tools.github.issue-validation}`
   - **Error**: "Invalid issue number '{value}'. Must be positive integer."

2. **Repository Context**
   - **Check**: Current directory is git repository
   - **Check**: Git remote is configured and accessible
   - **Check**: Current branch is known (not detached HEAD)
   - **Error**: "Not a git repository or no remote configured."
   - **Alternative**: Initialize git or configure remote

3. **RCA Existence**
   - **Check**: Bug analysis has been performed
   - **Check**: RCA comment exists on issue
   - **Action**: If no RCA found, recommend running `/phoenix:bug:analyze {issue-number}` first
   - **Reference**: `${config.memory.tools.github.comment-operations}`

4. **Working Directory State**
   - **Check**: No uncommitted changes in working directory
   - **Check**: No untracked files that would conflict
   - **Error**: "Uncommitted changes detected. Commit or stash changes before applying fix."
   - **Alternative**: Stash changes (`git stash`) or commit them first

5. **Agent Availability**
   - **Check**: Required agents are accessible
   - **Check**: `phoenix:project-keeper` agent exists
   - **Check**: `phoenix:repo-keeper` agent exists
   - **Check**: `phoenix:bug-implementer` agent exists
   - **Error**: "Required agent not found: {agent-name}"

## Steps

### 1. Initialize Workflow

**Intent**: Validate environment and prepare for fix implementation workflow

**Actions**:
- Execute all pre-flight checks
- Extract git remote URL for repository information
- Validate issue number format and range
- Confirm working directory is clean
- Verify RCA exists for issue
- Fail immediately if any validation fails

**Error Handling**:
- On validation failure: Display error with resolution steps
- On uncommitted changes: Guide user to commit or stash
- On missing RCA: Provide command to generate RCA
- On repository issues: Provide git configuration guidance

---

### 2. Fetch Issue and RCA

**Intent**: Retrieve bug issue information and previous analysis results

**Agent**: `phoenix:project-keeper`

**Orchestration**:
- Invoke agent using Task tool
- Pass: Issue number only
- Agent autonomously:
  - Fetches issue from GitHub
  - Locates RCA in issue comments
  - Extracts all relevant analysis details
  - Validates RCA completeness
  - Returns structured issue and RCA data

**Expected Output**: Complete issue details with RCA including why/where/what, fix recommendations, test requirements

**Error Handling**:
- Issue not found → Provide error context with verification steps
- RCA not found → Guide user to run analysis first
- Incomplete RCA → Warn user, suggest completing analysis
- Access denied → Guide user on authentication

---

### 3. Create Bug Fix Branch

**Intent**: Create dedicated feature branch for isolated bug fix implementation

**Agent**: `phoenix:repo-keeper`

**Orchestration**:
- Invoke agent using Task tool
- Pass: Issue number only
- Agent autonomously:
  - Builds branch name from conventions in memory
  - Creates branch from main/master
  - Switches to new branch
  - Validates branch creation succeeded
  - Returns branch name

**Expected Output**: Branch name (e.g., `bugfix/224-fix-authentication-error`)

**Branch Naming Reference**: `${config.memory.tools.git.branch-naming}`

**Error Handling**:
- Branch already exists → Provide options (switch, delete and recreate, use existing)
- Cannot create branch → Verify git permissions and repository state
- Base branch issues → Guide user to specify correct base branch

---

### 4. Implement Bug Fix

**Intent**: Execute bug fix implementation following TDD methodology and quality gates

**Agent**: `phoenix:bug-implementer`

**Orchestration**:
- Invoke agent using Task tool
- Pass: Issue number only
- Agent autonomously:
  - Fetches issue and RCA (from GitHub or memory)
  - Builds context from TDD methodology memory
  - Builds context from quality gates memory
  - Implements fix per RCA recommendations
  - Writes tests per RCA test requirements
  - Validates quality gates (tests, lint, build)
  - Documents implementation evidence
  - Returns implementation summary and evidence

**Expected Output**: Implementation evidence including files changed, tests added, quality gate results

**Quality Gates Reference**: `${config.memory.practices.implementation.quality-gates}`

**Error Handling**:
- Quality gate failure → Display failure details, guide user to fix
- Implementation error → Show agent error with context
- Test failures → Provide test output, suggest investigation
- Build failures → Show build errors, guide resolution

**CRITICAL**: Agent fetches RCA itself; command does NOT pass RCA context

---

### 5. Commit Changes

**Intent**: Create semantic commit with bug fix changes following convention standards

**Agent**: `phoenix:repo-keeper`

**Orchestration**:
- Invoke agent using Task tool
- Provide capability: "Create commit for bug fix issue #{issue-number}"
- Agent autonomously:
  - Stages changed files
  - Builds commit message from conventions in memory
  - Includes issue reference and co-authorship
  - Creates commit
  - Validates commit succeeded
  - Returns commit hash

**Expected Output**: Commit hash and message

**Commit Standards Reference**: `${config.memory.tools.git.commit-guidelines}`

**Error Handling**:
- Commit failure → Verify staged changes exist
- Pre-commit hooks fail → Show hook output, guide fixes
- GPG signing issues → Provide GPG configuration guidance

---

### 6. Push Branch and Create PR

**Intent**: Push bug fix branch to remote and create pull request for review

**Orchestration**:
- Push branch to remote repository
- Create pull request with RCA and fix details
- Link PR to issue automatically (Fixes #{issue-number})
- Add appropriate labels (bug, ready-for-review)
- Request reviewers if configured
- Capture PR URL for user

**PR Body Template**: `${config.templates.bug.pr-body}`

**PR Operations Reference**: `${config.memory.tools.git.pr-operations}`

**Error Handling**:
- Push failure → Verify remote access and authentication
- PR creation failure → Check permissions, provide manual alternative
- Network failure → Save PR body locally, guide manual creation

---

### 7. Link PR to Issue

**Intent**: Add PR comment to issue for tracking and visibility

**Orchestration**:
- Format comment with PR details
- Post comment to issue linking PR
- Confirm comment posted successfully

**Comment Template**: `${config.templates.bug.pr-link-comment}`

**Error Handling**:
- Comment post failure → PR still exists, provide manual link alternative
- Permission denied → PR and fix complete, only tracking link missing

---

### 8. Report Results

**Intent**: Communicate workflow completion, quality status, and next steps to user

**Success Path**:
- Display implementation summary
- Show quality gate results (all passed)
- Provide PR URL
- Show next steps:
  - Review PR
  - Wait for CI/CD checks
  - Request review from team
  - Merge when approved

**Failure Path**:
- Display error details with complete context
- Indicate what completed successfully (if partial)
- Provide resolution guidance
- Suggest alternative approaches or retry

**Output Format**:
```
✅ Bug Fix Applied Successfully

Issue: #{issue-number} - {title}
Branch: {branch-name}
Commit: {commit-hash}

Quality Gates:
  ✅ Tests passing ({passed}/{total})
  ✅ Linting passed
  ✅ Build successful
  ✅ No new security issues

🔗 Pull Request: {pr-url}

Next Steps:
  1. Review PR changes
  2. Wait for CI/CD checks to complete
  3. Request review from team
  4. Merge when approved

PR will automatically close issue #{issue-number} when merged.
```

---

## Output Requirements

### PR Body Structure

**Template**: `${config.templates.bug.pr-body}`

**Required Sections**:
- Issue reference (Fixes #{issue-number})
- Root cause summary (from RCA)
- Changes made (file-level summary)
- Test coverage (tests added/modified)
- Quality gates status (checkboxes with results)
- Implementation notes (risk level, considerations)
- Phoenix OS attribution with co-authorship

**Format**: Agents and templates determine exact formatting

### PR Title Format

**Pattern**: `fix(#{issue-number}): {brief-description}`

**Examples**:
- `fix(#224): resolve authentication token validation error`
- `fix(#156): handle null user in session middleware`

**Reference**: `${config.memory.tools.git.commit-guidelines}`

---

## Error Handling

### Issue Not Found

- **What**: Issue #{number} not found in repository
- **Why**: Invalid issue number, deleted issue, or lack of repository access
- **Fix**: Verify issue exists: `gh issue view {number}`
- **Alternative**: List available bug issues: `gh issue list --label bug`
- **Impact**: Cannot proceed with fix without valid issue reference

---

### No RCA Found

- **What**: No bug analysis found for issue #{number}
- **Why**: RCA not yet generated or not posted to issue
- **Fix**: Run analysis first: `/phoenix:bug:analyze {number}`
- **Alternative**: Manual analysis and implementation following `${config.memory.practices.bug-fixing.analysis-methods}`
- **Impact**: Fix may be incomplete or incorrect without proper analysis

---

### Uncommitted Changes Detected

- **What**: Uncommitted changes exist in working directory
- **Why**: Previous work not committed, or merge conflict resolution in progress
- **Fix**: Commit current changes: `git commit -am "your message"`
- **Alternative**:
  - Stash changes: `git stash push -m "temp"`
  - Create branch for current work first
  - Discard changes if not needed: `git checkout .`
- **Impact**: Cannot create clean bug fix branch with uncommitted changes

---

### Quality Gate Failures

- **What**: Quality gate check failed during implementation
- **Why**: Tests failing, linting errors, build issues, or security vulnerabilities
- **Fix**: Review failure details provided by agent
- **Alternative**:
  - Fix issues manually and retry
  - Skip non-critical gates with explicit approval
  - Commit partial fix for review
- **Impact**: Cannot create PR until quality standards met (or explicitly overridden)

**Quality Gate Details**:
- **Tests Failing**: Run tests locally: `npm test` or `pytest`
- **Linting Errors**: Run linter: `npm run lint` or `eslint .`
- **Build Failures**: Run build: `npm run build`
- **Security Issues**: Review security scan output

---

### Branch Creation Failure

- **What**: Failed to create bug fix branch
- **Why**: Branch already exists, permission issues, or detached HEAD state
- **Fix**: Check existing branches: `git branch -a`
- **Alternative**:
  - Use existing branch: `git checkout {branch-name}`
  - Delete and recreate: `git branch -D {branch-name} && /phoenix:bug:apply-fix {number}`
  - Rename current branch: `git branch -m {new-name}`
- **Impact**: Cannot isolate fix without dedicated branch

---

### PR Creation Failure

- **What**: Failed to create pull request
- **Why**: Authentication failure, network issue, permission denied, or PR already exists
- **Fix**: Verify GitHub authentication: `gh auth status`
- **Alternative**:
  - Use GitHub web UI to create PR manually
  - Use `gh pr create` CLI directly
  - Push branch and create PR later
- **Impact**: Code is fixed and committed, only PR creation failed (can create manually)

---

## Decision Trees

### Should Fix Proceed?

```
Is issue number valid?
├─ NO → Error: Invalid issue number
└─ YES → Does issue exist?
    ├─ NO → Error: Issue not found
    └─ YES → Does RCA exist?
        ├─ YES → Is working directory clean?
        │   ├─ YES → Proceed with fix
        │   └─ NO → Error: Uncommitted changes
        └─ NO → Guide: Run /phoenix:bug:analyze first
```

---

### What if Quality Gates Fail?

```
Did all quality gates pass?
├─ YES → Proceed to commit and PR
└─ NO → Which gates failed?
    ├─ Tests Failed
    │   └─ Review test output
    │       ├─ Fix code and retry
    │       └─ Update tests if RCA incorrect
    ├─ Linting Failed
    │   └─ Run linter
    │       ├─ Auto-fix: npm run lint:fix
    │       └─ Manual fix required
    ├─ Build Failed
    │   └─ Review build errors
    │       └─ Fix compilation/dependency issues
    └─ Security Issues
        └─ Review vulnerabilities
            ├─ Update dependencies
            └─ Fix vulnerable code patterns
```

---

### Handle Existing Branch?

```
Does branch already exist?
├─ NO → Create new branch, proceed
└─ YES → Ask user:
    ├─ Switch to existing → Checkout branch, proceed with fix
    ├─ Delete and recreate → Delete old, create new, proceed
    └─ Abort → Stop workflow, user resolves manually
```

---

## Quality Checklist

Before completing workflow, verify:

- [ ] All pre-flight checks passed
- [ ] Issue and RCA fetched successfully
- [ ] Bug fix branch created
- [ ] Fix implemented per RCA recommendations
- [ ] All quality gates passed:
  - [ ] Tests passing
  - [ ] Linting passed
  - [ ] Build successful
  - [ ] No new security issues
- [ ] Changes committed with proper message
- [ ] Branch pushed to remote
- [ ] Pull request created and linked to issue
- [ ] User provided with PR URL and next steps

---

## See Also

### Memory References

- **RCA Guidelines**: `${config.memory.practices.bug-fixing.rca-guidelines}` - Root cause analysis methodology
- **Quality Gates**: `${config.memory.practices.implementation.quality-gates}` - Quality requirements
- **Commit Guidelines**: `${config.memory.tools.git.commit-guidelines}` - Commit message standards
- **PR Operations**: `${config.memory.tools.git.pr-operations}` - Pull request creation
- **Branch Naming**: `${config.memory.tools.git.branch-naming}` - Branch naming conventions
- **Quality Standards**: `${config.memory.practices.best-practices.testing}` - Testing and quality practices

### Templates

- **PR Body**: `${config.templates.bug.pr-body}` - Pull request body structure
- **PR Link Comment**: `${config.templates.bug.pr-link-comment}` - Issue comment format

### Related Commands

- `/phoenix:bug:analyze` - Generate RCA before applying fix
- `/phoenix:impl:commit` - Create commits during implementation
- `/phoenix:gh:create-pr` - Create pull request independently

---

**Version**: 2.0.0
**Last Updated**: 2025-11-25
**Status**: Active
**Changes**: Comprehensive refactor to align with Phoenix OS command philosophy - removed RCA context passing (CRITICAL), added orchestrator type, clarified WHAT vs HOW, enhanced error contexts with alternatives and impact, added decision trees
