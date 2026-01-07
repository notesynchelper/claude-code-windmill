---
name: windmill-cli
description: This skill provides guidance for using the Windmill CLI (wmill) to manage scripts, workflows, variables, resources, and other automation tasks. It should be used when the user wants to create, push, run, or sync Windmill resources, or when they mention "wmill", "windmill", or related automation workflows.
---

# Windmill CLI Skill

This skill enables efficient management of Windmill resources through the wmill command-line interface.

## When to Use

This skill should be triggered when:
- User mentions "windmill", "wmill", or Windmill-related operations
- User wants to create, push, run scripts or workflows
- User wants to sync local resources with remote Windmill instance
- User wants to manage variables, resources, schedules, or triggers
- User wants to monitor workers or queues

## Server Configuration

Before using this skill, configure your Windmill instance:
- **Server**: `https://windmill.example.com/` (replace with your server URL)
- **Workspace**: `<workspace_name>` (replace with your workspace)
- **Default Language**: bun (TypeScript)

To add a workspace:
```bash
wmill workspace add <name> <workspace_id> <remote_url> --token <token>
```

## Core Workflows

### 1. Initialize a New Project

To start a new Windmill project in the current directory:

```bash
wmill init --use-default
```

This creates `wmill.yaml` and `wmill-lock.yaml` configuration files.

### 2. Script Management

#### Create a Script

To create a new TypeScript/Bun script:

```bash
mkdir -p u/<username>
wmill script bootstrap u/<username>/<script_name> bun
```

This generates:
- `<script_name>.ts` - The script code
- `<script_name>.script.yaml` - Script metadata

**Supported languages:** bun, deno, python3, bash, go, php, powershell, rust, java, csharp

#### Push Script to Remote

```bash
wmill script push u/<username>/<script_name>.ts
```

#### Run a Script

```bash
wmill script run u/<username>/<script_name>
# With parameters:
wmill script run u/<username>/<script_name> -d '{"param":"value"}'
```

### 3. Workflow Management

#### Create a Workflow

```bash
mkdir -p f/<folder>
wmill flow bootstrap f/<folder>/<flow_name>
```

#### Push and Run Workflow

```bash
wmill flow push <file_path> <remote_path>
wmill flow run f/<folder>/<flow_name>
```

### 4. Sync Operations

#### Pull Remote Resources

To download all remote resources to local:

```bash
wmill sync pull
```

#### Push Local Changes

To upload local changes to remote:

```bash
wmill sync push
```

### 5. Variable Management

To add a variable directly:

```bash
wmill variable add "<value>" u/<username>/<var_name>
```

### 6. Monitoring

To check workers and queues (requires instance-level access):

```bash
wmill workers --base-url "https://windmill.example.com/" --token <token>
wmill queues --base-url "https://windmill.example.com/" --token <token>
```

## Project Structure

A typical Windmill project structure:

```
project/
├── wmill.yaml              # Project configuration
├── wmill-lock.yaml         # Lock file
├── u/                      # User scripts (u/<username>/)
│   └── <username>/
│       ├── script.ts
│       └── script.script.yaml
├── f/                      # Flows (f/<folder>/)
│   └── <folder>/
│       └── flow.flow/
│           └── flow.yaml
└── g/                      # Groups (optional)
```

## Global Options

All wmill commands support these options:

| Option | Description |
|--------|-------------|
| `--workspace <name>` | Target workspace |
| `--token <token>` | API token |
| `--base-url <url>` | API base URL |
| `--debug` | Show debug logs |
| `--show-diffs` | Show sync differences |

## Reference

For the complete command reference, see `references/commands.md`.
