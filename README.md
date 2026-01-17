# GreenFieldProj

**Your OS for spec-driven development** - An agentic system that defines how to build software deterministically for enterprise-grade delivery.

## What is Fluidic SDLC

**Fluidic SDLC** is a philosophy that prioritizes adaptive execution over rigid workflows. Unlike traditional methodologies that prescribe specific tools and rigid processes, Fluidic SDLC adapts to available tools, contexts, and constraints while maintaining deterministic outcomes.

### Core Philosophy

Traditional approach: `Tool Required → Process Fails if Unavailable → Developer Blocked`

Fluidic approach: `Start with intent → Agentic System selects method → Workflows adapt to needs → Consistent memory and context → Deliver consistent outcomes`

### Three Core Tenets

1. **Intent-Driven, Tool-Agnostic Execution**: Focus on outcomes, adapt to available tools and existing toolchains. Teams work with what they have, not what's prescribed.

2. **Context-Aware Decision Making**: Behavior adapts based on environment (dev, staging, prod), available tools (CLI, API, manual), user expertise, and time constraints.

3. **Agentic System Architecture**: Specialized AI agents collaborate autonomously to deliver deterministic outcomes through distributed expertise and self-correction.

### Goals

- Transform AI copilots from non-deterministic to deterministic for enterprise viability
- Ship quality code on the first try, not the fifth
- Remove tooling blockers through adaptive execution
- Enable consistent outcomes despite varying contexts
- Scale collaboration without rigid coordination

Read more: [`docs/philosophy/index.md`](docs/philosophy/index.md)

## What is Phoenix OS

Phoenix OS is an agentic framework that implements Fluidic SDLC principles for spec-driven development. It orchestrates specialized AI agents through cognitive flows to deliver enterprise-grade code generation.

### Key Features

- **Adaptive Execution**: Works with your existing tools (GitHub CLI, MCP servers, direct APIs)
- **Specialized Agents**: AI agents with defined roles (Tech Lead, Scrum Master, Developer, Tester)
- **Memory System**: Persistent knowledge that accumulates architecture patterns, best practices, and standards
- **Cognitive Flows**: Commands that orchestrate agent execution based on intent
- **Deterministic Outcomes**: Consistent, predictable results through structured workflows

### Core Components

- **Commands**: Entry points that orchestrate agent execution (`core/commands/`)
- **Agents**: Specialized personas that execute tasks (`core/agents/`)
- **Memory**: Component-agnostic knowledge repository (`core/memory/`)

## What is Vanguard

[To be added]

## Supported AI Agents

Phoenix OS is designed to work with multiple AI agent platforms:

- **Claude Code**: Anthropic's official CLI for Claude
- **GitHub Copilot**: GitHub's AI pair programmer
- **Cursor**: AI-first code editor
- **Codex**: OpenAI's code generation models
- **[Additional platforms as support expands]**

## Installation Instructions

### Prerequisites

- Node.js 14.0 or higher
- npm (comes with Node.js)

### Install Phoenix OS

#### Method 1: Install from GitHub Release (Recommended)

Install directly from the latest release:

```bash
# Install the latest stable release
npm install -g [Your repository URL]/releases/download/v0.1.0/phoenix-os-0.1.0.tgz

# Verify installation
phoenix --version
```

Replace `v0.1.0` with the desired version. Visit the [Releases page]([Your repository URL]/releases) to find all available versions.

**Benefits:**
- No need to clone the repository
- Pre-built and tested package
- Works across all platforms (Windows, macOS, Linux)
- Fastest installation method

#### Method 2: Install from Source

For development or testing specific branches:

**Prerequisites (additional):**
- Git
- SSH access to GitHub (SSH keys configured)

```bash
# 1. Clone the repository using SSH
git clone git@github.com:nagarro-digital/phoenix-os.git
cd phoenix-os

# 2. Checkout specific branch if needed (optional)
git checkout branch-name

# 3. Pack and install globally
npm pack
npm install -g phoenix-os-0.1.0.tgz

# 4. Verify installation
phoenix --version
```

This will install the `phoenix` command globally on your system.

**Note**: Direct installation via `npm install -g git+...` has known issues on Windows due to npm's handling of git repositories with symlinks and complex directory structures. The `npm pack` + `npm install -g` approach is the recommended method.

### Initialize a New Project

Once installed, you can create a new Phoenix OS powered project:

```bash
# Create new project in subdirectory
phoenix init --project-name <project-name> --ai <copilot>

# Initialize in current directory
cd my-existing-project
phoenix init --ai <copilot>
```

**Example:**
```bash
# Create new project
phoenix init --project-name my-awesome-app --ai claude

# Or use backward compatible syntax
phoenix init my-awesome-app --ai claude

# Interactive mode
phoenix init
# 1. Prompts for AI copilot
# 2. Asks: Initialize in current directory or create new project?
# 3. If new project: prompts for project name
```

**Currently Supported AI Copilots:**
- `claude` - Claude Code (Anthropic)
- More copilots coming soon (GitHub Copilot, Cursor, etc.)

### What Gets Created

The `phoenix init` command creates a new project with the following structure:

```
my-awesome-app/
├── .claude/                    # Claude Code configuration
│   ├── agents/                # Phoenix OS agents
│   └── commands/              # Phoenix commands
│
├── .phoenix-os/               # Phoenix OS framework
│   ├── core/                 # Core memory, templates, practices
│   └── project/              # Project-specific data
│       └── specs/            # Specification files
│
├── src/                       # Your source code
│
├── CLAUDE.md                  # AI copilot configuration (updated paths)
├── README.md                  # Project documentation
├── LICENSE                    # License file
└── .gitignore                 # Git ignore rules
```

**Key Components:**

- **`.claude/`**: Contains agents and commands for Claude Code integration
- **`.phoenix-os/core/`**: Framework files (memory, templates, best practices)
- **`.phoenix-os/project/specs/`**: Your project specifications
- **`CLAUDE.md`**: Configuration file with updated paths for your project
- **`src/`**: Your application source code

### Getting Started with Your Project

After initialization:

```bash
# Navigate to your project
cd my-awesome-app

# Initialize git (if not already done)
git init
git add .
git commit -m "Initial commit with Phoenix OS"

# Start developing with your AI copilot
# Open in Claude Code, Cursor, or your preferred editor
```

### Updating an Existing Project

If you already have a project and want to add or update Phoenix OS files:

```bash
# Navigate to your project directory
cd my-existing-project

# Run init command without project name
phoenix init --ai claude
```

**What happens:**
1. Phoenix detects the directory exists and prompts: "Update Phoenix OS files in existing project? (y/n)"
2. If you choose 'y', it shows a diff of what will be updated
3. You confirm the update
4. Phoenix updates only `.claude/`, `.phoenix-os/`, and `CLAUDE.md`
5. Your existing code in `src/`, `README.md`, `package.json`, etc. is **preserved**

**Update Mode Behavior:**
- ✅ Updates: `.claude/`, `.phoenix-os/`, `CLAUDE.md`
- ❌ Preserves: `src/`, `README.md`, `LICENSE`, `.gitignore`, `package.json`, all other files

This allows you to:
- Upgrade Phoenix OS to the latest version
- Add Phoenix OS to an existing project
- Refresh Phoenix OS files without losing your code

### Verification

To verify Phoenix OS is installed correctly:

```bash
# Check if phoenix command is available
phoenix --version

# Or try the help command
phoenix --help
```

### Updating Phoenix OS

#### Update from GitHub Release (Recommended)

```bash
# Update to the latest version
npm install -g [Your repository URL]/releases/download/v0.1.0/phoenix-os-0.1.0.tgz

# Verify update
phoenix --version
```

#### Update from Source

```bash
# 1. Navigate to the cloned repository
cd phoenix-os
git pull origin main

# 2. Pack and reinstall
npm pack
npm uninstall -g phoenix-os
npm install -g phoenix-os-0.1.0.tgz

# 3. Verify update
phoenix --version
```

### Uninstall

To remove Phoenix OS:

```bash
npm uninstall -g phoenix-os
```

## SDLC Phases Supported

Phoenix OS supports multiple development scenarios:

### Greenfield Development
Starting new projects from scratch with full spec-driven approach:
- Requirements analysis and technical design
- Interface-first development with TDD
- Feature breakdown into vertical slices
- Automated test suite generation

### Brownfield Development
Working with existing codebases:
- Code analysis and architecture understanding
- Incremental refactoring with safety
- Legacy test coverage addition
- Pattern extraction and documentation

### Prototyping
Rapid proof-of-concept development:
- Quick iteration on ideas
- Minimal viable implementation
- Validation-focused testing
- Path to production-ready code

## Repository Structure

```
phoenix-os/
├── core/
│   ├── commands/        # Command definitions
│   ├── agents/          # Agent definitions
│   └── memory/          # Knowledge repository
│       └── tools/       # Tool-specific patterns
├── docs/
│   ├── ADRs/            # Architecture Decision Records
│   └── philosophy/      # Core principles and design
├── CLAUDE.md            # Configuration
└── README.md            # This file
```

## Documentation

- **Philosophy**: [`docs/philosophy/index.md`](docs/philosophy/index.md)
- **Design Principles**: [`docs/philosophy/design-principles.md`](docs/philosophy/design-principles.md)
- **Components**: [`docs/philosophy/components/`](docs/philosophy/components/)
- **GitHub Integration**: [`core/memory/tools/github/`](core/memory/tools/github/)

## 🤝 Contributing

We welcome contributions to Phoenix OS! Whether you're fixing bugs, improving documentation, or proposing new features, check out our [Contributing Guide](CONTRIBUTING.md) to get started.

### Quick Start for Contributors

1. Read our [Code of Conduct](CODE_OF_CONDUCT.md)
2. Check the [Contributing Guide](CONTRIBUTING.md) for development setup
3. Browse [good first issues]([Your repository URL]/labels/good-first-issue)
4. Submit your first pull request!

## 🔥 Contributors

Phoenix OS is built by a growing community of contributors. See our [Contributors](CONTRIBUTORS.md) page to learn about our Phoenix badge system and recognize those who help make this project better.

### Core Team

- **🔥 Phoenix Eternal** (Owners)
  - **[Kapil Viren Ahuja](https://github.com/kapilvirenahuja)** - Primary Maintainer
  - **[Nitesh Soni](https://github.com/niteshsoni11)** - Core Owner

- **🌟 Phoenix Rising** (Elite Contributors)
  - **[Karry Reddy](https://github.com/karri-reddy-nagarro)** - Elite Contributor
  - **[Madhur Madan](https://github.com/madhurmadan)** - Core Contributor

Your contributions help Phoenix OS rise stronger! Start your journey from Spark 🔥 to Phoenix today.

## Maintainers

- **Kapil Viren Ahuja** - Primary maintainer
- **Madhur Madan** - Core contributor
- **Vinay Singh** - Core contributor

## License

MIT License

Copyright (c) 2025 Nagarro Digital

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Support

For issues and questions, please visit: [Your repository URL]/issues
