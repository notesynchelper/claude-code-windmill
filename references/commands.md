# Windmill CLI Command Reference

> Server: https://windmill.example.com/ (replace with your server URL)
> Workspace: <workspace_name> (replace with your workspace)

---

## 1. Basic Commands

### Version and Upgrade
```bash
# Check version
wmill --version
# Output: CLI version: x.x.x

# Upgrade CLI
wmill upgrade
```

### Initialize Project
```bash
# Initialize Windmill project in current directory
wmill init --use-default
# Creates wmill.yaml and wmill-lock.yaml
```

---

## 2. Workspace Management

```bash
# Add workspace
wmill workspace add <name> <workspace_id> <remote_url> --token <token>

# Check current user
wmill workspace whoami

# Switch workspace
wmill workspace switch <workspace_name>

# Remove workspace configuration
wmill workspace remove <workspace_name>

# Bind Git branch to workspace
wmill workspace bind
wmill workspace unbind
```

---

## 3. Sync Commands

### sync pull - Pull Remote Resources
```bash
wmill sync pull
# Example output:
# remote (<workspace>) -> local: 0 changes to apply
```

### sync push - Push Local to Remote
```bash
wmill sync push
```

**Options:**
- `--show-diffs` - Show detailed differences

---

## 4. Script Management (script)

### Create Script
```bash
# Create Bun/TypeScript script
wmill script bootstrap <path> bun
# Example:
wmill script bootstrap u/<username>/test_script bun
# Creates: test_script.ts and test_script.script.yaml
```

**Supported languages:** bun, deno, python3, bash, go, php, powershell, rust, java, csharp

### Push Script
```bash
wmill script push <script_file.ts>
# Example:
wmill script push u/<username>/test_script.ts
# Output: Script u/<username>/test_script.ts pushed
```

### Run Script
```bash
wmill script run <path>
# Example:
wmill script run u/<username>/test_script
# Output:
# job=<job_id>
# Job Completed
# "Hello world"
```

**Run Options:**
- `-d '{"key":"value"}'` - Pass JSON parameters
- `--silent` - Silent mode

### View Script Content
```bash
wmill script show <path>
```

---

## 5. Workflow Management (flow)

### Create Workflow
```bash
wmill flow bootstrap <path>
# Example:
wmill flow bootstrap f/test/demo_flow
# Creates directory: demo_flow.flow/flow.yaml
```

### Push Workflow
```bash
wmill flow push <file_path> <remote_path>
```

### Run Workflow
```bash
wmill flow run <path>
wmill flow run <path> -d '{"param":"value"}'
```

### Generate Lock Files
```bash
wmill flow generate-locks
```

---

## 6. Variable Management (variable)

### Add Variable
```bash
wmill variable add <value> <remote_path>
# Example:
wmill variable add "test_value_123" u/<username>/test_var
# Output: Variable u/<username>/test_var pushed
```

### Push Variable File
```bash
wmill variable push <file_path> <remote_path>
```

---

## 7. Resource Management (resource)

### Push Resource
```bash
wmill resource push <file_path> <remote_path>
```

---

## 8. Schedule Management (schedule)

### Push Schedule
```bash
wmill schedule push <file_path> <remote_path>
```

---

## 9. Trigger Management (trigger)

### Push Trigger
```bash
wmill trigger push <file_path> <remote_path>
```

---

## 10. Folder Management (folder)

### Push Folder Configuration
```bash
wmill folder push <file_path> <remote_path>
```

---

## 11. App Management (app)

### Create New App
```bash
wmill app new
```

### Push App
```bash
wmill app push <file_path> <remote_path>
```

### Development Server
```bash
wmill app dev
```

### Lint App
```bash
wmill app lint [app_folder]
```

---

## 12. User Management (user)

### Add User
```bash
wmill user add <email> [password]
```

### Remove User
```bash
wmill user remove <email>
```

### Create Token
```bash
wmill user create-token
```

---

## 13. Jobs Management (jobs)

### Export Jobs
```bash
wmill jobs pull --skip-worker-check
# Output:
# Successfully pulled N completed jobs to completed_jobs.json
# Successfully pulled N queued jobs to queued_jobs.json
```

### Import Jobs
```bash
wmill jobs push
```

**Options:**
- `-c <file>` - Specify completed jobs output file
- `-q <file>` - Specify queued jobs output file
- `--skip-worker-check` - Skip worker check

---

## 14. Monitoring Commands

### View Workers
```bash
wmill workers --base-url "https://windmill.example.com/" --token <token>
# Example output:
# Worker Group: default (2 workers)
# ┌──────────────────────────┬─────────────┬───────────┬────────┐
# │  Worker ID               │  Host       │  Queues   │  Jobs  │
# └──────────────────────────┴─────────────┴───────────┴────────┘
```

### View Queues
```bash
wmill queues --base-url "https://windmill.example.com/" --token <token>
# Example output:
#            Running Waiting Later Suspended RPS (30s)
# bun        0       0       1     0         0.007
# deno       0       0       0     0
```

---

## 15. Development Server (dev)

```bash
wmill dev
# Starts HMR development server
```

**Options:**
- `--includes <pattern...>` - Filter paths

---

## 16. Global Options

All commands support the following options:

| Option | Description |
|--------|-------------|
| `--workspace <name>` | Specify workspace |
| `--token <token>` | Specify API Token |
| `--base-url <url>` | Specify API base URL |
| `--debug` / `--verbose` | Show debug logs |
| `--show-diffs` | Show sync differences |
| `--config-dir <dir>` | Specify config directory |

---

## 17. Project File Structure

```
windmill/
├── wmill.yaml              # Project configuration
├── wmill-lock.yaml         # Lock file
├── u/                      # User scripts
│   └── <username>/
│       ├── test_script.ts
│       └── test_script.script.yaml
├── f/                      # Workflows
│   └── test/
│       └── demo_flow.flow/
│           └── flow.yaml
├── completed_jobs.json     # Exported completed jobs
└── queued_jobs.json        # Exported queued jobs
```
