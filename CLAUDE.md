# CLAUDE.md

GreenFieldProj configuration for Claude Code.

## Overview

Phoenix OS is an agentic framework for spec-driven development that transforms AI copilots from non-deterministic to deterministic behavior for enterprise-grade code generation. It orchestrates specialized agents through cognitive flows to deliver quality code following the Fluidic SDLC philosophy.


## Configuration

```yaml
configuration:
  project:
    name: GreenFieldProj
    type: Application

  github:
    repo: [Your repository URL]

  memory:
    core: ./.phoenix-os/core/memory/
    architecture: ./.phoenix-os/core/memory/practices/architecture/
    tech-stack: ./.phoenix-os/core/memory/practices/tech-stack/
    best-practices: ./.phoenix-os/core/memory/practices/best-practices/
    practices:
      implementation:
        path: ./.phoenix-os/core/memory/practices/implementation/
        quality-gates: quality-gates.md
        evidence-tracking: evidence-tracking.md
      bug-fixing:
        path: ./.phoenix-os/core/memory/practices/bug-fixing/
        rca-guidelines: rca-guidelines.md
        analysis-methods: analysis-methods.md
    team:
      path: ./.phoenix-os/core/memory/team/
      estimation: estimation.md
    tools:
      git:
        path: ./.phoenix-os/core/memory/tools/git/
        history-analysis: history-analysis.md
      github:
        path: ./.phoenix-os/core/memory/tools/github/
        commit-guidelines: commit-guidelines.md
        commit-operations: commit-operations.md
        pr-operations: pr-operations.md
        issue-operations: issue-operations.md
      debugging:
        path: ./.phoenix-os/core/memory/tools/debugging/
        breakpoint-debugging: breakpoint-debugging.md
        logging-patterns: logging-patterns.md
        stack-trace-reading: stack-trace-reading.md
      dependencies:
        path: ./.phoenix-os/core/memory/tools/dependencies/
        version-analysis: version-analysis.md
      integration:
        path: ./.phoenix-os/core/memory/tools/integration/
        api-testing: api-testing.md
      logging:
        path: ./.phoenix-os/core/memory/tools/logging/
        patterns: patterns.md

  commands:
    core: ./.claude/commands/

  agents:
    core: ./.claude/agents/

  templates:
    path: ./.phoenix-os/core/templates/plan/
    issue-details: issue-details.md
    impl:
      path: ./.phoenix-os/core/templates/impl/
      spec: spec.md
      tech-design: tech-design.md
      ref-code: ref-code.md
      todo: todo.md
      bug-fix-analysis: bug-fix-analysis.md
    bug:
      path: ./.phoenix-os/core/templates/bug/
      rca: rca.md
      evidence: evidence.md
      github-comment: github-comment.md
      pr-body: pr-body.md
      pr-link-comment: pr-link-comment.md

  stm:
    base-path: .phoenix-os/project/work/
    naming: {issue-number}

  worktree:
    base-path: ../worktrees/phoenix-os/
    naming: issue-{number}
```
