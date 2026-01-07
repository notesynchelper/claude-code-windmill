# Claude Code Windmill CLI Skill

A [Claude Code](https://claude.com/claude-code) skill for managing [Windmill](https://www.windmill.dev/) resources through the wmill command-line interface.

## What is this?

This is a Claude Code skill that provides guidance for using the Windmill CLI (wmill) to manage scripts, workflows, variables, resources, and other automation tasks. When you mention "windmill", "wmill", or related operations, Claude Code will automatically use this skill to help you.

## Installation

### Option 1: Add as a project skill

Copy the contents of this repository to your project's `.claude/skills/windmill-cli/` directory:

```
your-project/
└── .claude/
    └── skills/
        └── windmill-cli/
            ├── SKILL.md
            └── references/
                └── commands.md
```

### Option 2: Clone directly

```bash
# Navigate to your project's .claude/skills directory
cd your-project/.claude/skills

# Clone this repository
git clone https://github.com/<your-username>/claude-code-windmill.git windmill-cli
```

## Configuration

Before using, configure the skill for your Windmill instance:

1. Open `SKILL.md` and update the Server Configuration section:
   - Replace `https://windmill.example.com/` with your Windmill server URL
   - Replace `<workspace_name>` with your workspace name

2. Add your workspace to wmill CLI:
   ```bash
   wmill workspace add <name> <workspace_id> <server_url> --token <your_token>
   ```

## Usage

Once installed, simply ask Claude Code to help with Windmill tasks:

- "Create a new Windmill script"
- "Push my script to Windmill"
- "Sync my local Windmill resources"
- "Show me how to create a workflow"
- "Check Windmill worker status"

## Features

This skill covers:

- **Script Management**: Create, push, and run scripts in multiple languages (TypeScript/Bun, Python, Go, etc.)
- **Workflow Management**: Create and manage complex automation workflows
- **Sync Operations**: Keep local and remote resources in sync
- **Variable & Resource Management**: Manage configuration and secrets
- **Monitoring**: Check worker and queue status

## File Structure

```
claude-code-windmill/
├── README.md           # This file
├── LICENSE             # MIT License
├── SKILL.md            # Main skill definition
└── references/
    └── commands.md     # Complete command reference
```

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI
- [Windmill CLI (wmill)](https://www.windmill.dev/docs/cli) installed
- Access to a Windmill instance

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Related

- [Windmill](https://www.windmill.dev/) - Open-source developer platform for scripts, workflows, and UIs
- [Windmill CLI Documentation](https://www.windmill.dev/docs/cli)
- [Claude Code](https://claude.com/claude-code) - Anthropic's CLI for Claude
