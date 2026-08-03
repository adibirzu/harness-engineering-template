# Harness Engineering GitHub Template

A lightweight, agent-first template for building, auditing, and maintaining AI coding agent harnesses. Designed for tools like Claude Code, Antigravity (AGY), Codex, and OpenCode.

## Overview

This repository provides a battle-tested harness structure based on five essential subsystems:

1. **Instructions (`AGENTS.md` / `CLAUDE.md`)**: The central entry point, working rules, and definition of done for coding agents.
2. **State Tracking (`feature_list.json`, `progress.md`)**: Structured schema-validated feature queue and append-only progress log to track work across turns.
3. **Verification Gates (`init.sh`)**: Executable pre-flight script that verifies dependencies, linting, and tests before claiming completion.
4. **Session Handoff (`session-handoff.md`)**: Clear checkpoint routine for multi-session resumption without losing context or scope boundaries.
5. **Bundled Harness Creator Skill (`.agents/skills/harness-creator/`)**: Automated scripts to build, audit, and benchmark agent harnesses locally.

---

## Repository Structure

```text
├── AGENTS.md                 # Primary system rules and working guidelines for AI agents
├── CLAUDE.md                 # Symlink to AGENTS.md for Claude Code compatibility
├── feature_list.json         # Structured feature queue with dependencies and evidence requirements
├── feature_list.schema.json  # JSON schema for validating feature tracking
├── init.sh                   # Automated verification & environment setup script
├── progress.md               # Append-only record of completed features and verification logs
├── session-handoff.md        # Session state handoff checkpoint for resuming work
└── .agents/skills/
    └── harness-creator/      # Skill with node scripts for scaffold, audit, and benchmarking
```

---

## Quick Start

### 1. Using this Template
Click **"Use this template"** on GitHub or run:

```bash
gh repo create my-project --template adibirzu/harness-engineering-template --public
```

### 2. Scaffold / Audit Your Harness
Run the included harness creator scripts:

```bash
# Audit an existing harness score across the 5 subsystems:
node .agents/skills/harness-creator/scripts/validate-harness.mjs --target .

# Scaffold/update harness files for a new project:
node .agents/skills/harness-creator/scripts/create-harness.mjs --target .
```

---

## The 5 Subsystems of Harness Engineering

| Subsystem | Primary Artifact | Purpose |
|---|---|---|
| **Instructions** | `AGENTS.md` | Invariants, tool permissions, safety boundaries, working style |
| **State** | `feature_list.json` | Feature hierarchy, dependencies, test evidence, active task pointer |
| **Verification** | `init.sh` | Mandatory automated checks (lint, test, build) before declaring done |
| **Scope** | Done criteria | Hard boundaries preventing agent overreach or premature completion |
| **Lifecycle** | `session-handoff.md` | Handoff records for seamless context resumption across sessions |

---

## Attribution & Reference

Inspired by and built from the [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) specification by Walking Labs.
