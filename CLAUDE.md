# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Everything Claude Code** is a production-ready collection of Claude Code configurations packaged as a plugin. It includes agents, skills, hooks, commands, rules, and MCP configurations evolved over 10+ months of daily use building real products.

This is a **configuration collection**, not a built package - there are no build/test commands to run. The repository provides Claude Code components that users install either as a plugin or by copying files to `~/.claude/`.

## Repository Architecture

```
everything-claude-code/
├── agents/           # Subagents for delegated specialized tasks (9 agents)
├── commands/         # Slash commands for workflow execution (14 commands)
├── skills/           # Workflow definitions and domain knowledge (11 skills)
├── rules/            # Always-follow guidelines (8 rules)
├── hooks/            # Trigger-based automations (hooks.json + scripts)
├── contexts/         # Dynamic system prompt injection (dev/review/research modes)
├── mcp-configs/      # MCP server configurations (14 integrations)
├── plugins/          # Plugin packages and extensions
├── examples/         # Template configurations
└── .claude-plugin/   # Plugin manifest files
```

**Component Relationships:**
- Commands invoke Agents and reference Skills
- Agents have limited tool access and specific models (opus for complex tasks)
- Skills provide reusable workflow knowledge
- Rules apply as cross-cutting guidelines
- Hooks automate actions based on tool events (PreToolUse, PostToolUse, Stop, etc.)

## File Formats

**Agents** (`agents/*.md`):
```markdown
---
name: agent-name
description: What it does
tools: Read, Grep, Glob, Bash
model: opus
---
Instructions...
```

**Commands** (`commands/*.md`):
```markdown
---
description: Brief description
---
# Command Name
Instructions...
```

**Skills** (`skills/*/`): Directories containing markdown documentation for workflows

**Hooks** (`hooks/hooks.json`): JSON with matcher expressions and shell commands

## Key Workflows

- `/tdd` - RED->GREEN->REFACTOR cycle, 80%+ coverage required
- `/plan` - Implementation planning before coding
- `/code-review` - Code quality and security review
- `/build-fix` - Fix build errors
- `/e2e` - Playwright E2E test generation

## Important Design Principles

From the rules in this repo:

1. **Immutability** - Never mutate objects or arrays (use spread, map, filter)
2. **Many Small Files** - 200-400 lines typical, 800 max per file
3. **TDD Mandatory** - Write tests first, 80% minimum coverage
4. **No Hardcoded Secrets** - Use environment variables
5. **Delegation** - Use subagents for complex features, reviews, and architecture decisions

## External Documentation

The guides explain the philosophy and advanced usage:
- [Shorthand Guide](https://x.com/affaanmustafa/status/2012378465664745795) - Foundations
- [Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - Advanced techniques (token optimization, memory persistence, verification loops)

## Contributing

See CONTRIBUTING.md for guidelines. File naming: lowercase with hyphens (e.g., `python-reviewer.md`).
