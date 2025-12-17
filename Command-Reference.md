# Command Reference
Quick reference for all FS25 Mod Monitor commands.

> 💡 **Tip:** For detailed examples and workflows, see [Using Commands](Using-Commands)

## Quick Command List
```bash
python run.py <command>
```

| Command | Description |
|---------|-------------|
| `setup` | First-time setup (creates config, installs deps) |
| `install` | Install/update Python dependencies |
| `test` | Run all tests (FTP + Discord + Status) |
| `test-ftp` | Test FTP/SFTP connection only |
| `test-discord` | Test Discord webhook only |
| `test-mod <file>` | Test mod parser on specific .zip file |
| `run` | Run the monitor once |
| `monitor` | Alias for `run` |
| `status` | Show current configuration |
| `update` | Pull latest changes from GitHub |
| `clean` | Remove cache files and temporary data |
| `help` | Show available commands |

## Setup Commands

### `python run.py setup`
**Purpose:** First-time setup wizard  
**When to use:** Once, after cloning repository  
**What it does:**
- Copies `config.example.py` → `config.py`
- Installs Python dependencies
- Shows next steps

**Example output:**
```
✓ Created config.py from template
⚠️  Please edit config.py with your credentials!
✓ Dependencies installed!
```

### `python run.py install`

**Purpose:** Install or update dependencies  
**When to use:**
- After updating the project
- If you get "No module named..." errors
- To ensure packages are current

**What it installs:**
- paramiko (FTP/SFTP)
- requests (Discord webhooks)

## Testing Commands

### `python run.py test`
**Purpose:** Test all components at once  
**When to use:**
- Before first run
- After configuration changes
- Troubleshooting issues

**What it tests:**
1. FTP/SFTP connection
2. Discord webhook
3. Configuration validity

**Exit codes:**
- `0` = All tests passed
- `1` = One or more tests failed

### `python run.py test-ftp`
**Purpose:** Test only FTP/SFTP connection  
**When to use:**
- Connection issues
- Verifying server credentials
- Checking mods path

**What it shows:**
- Connection success/failure
- Found mods count
- Sample filenames

### `python run.py test-discord`
**Purpose:** Test only Discord webhook  
**When to use:**
- Notifications not appearing
- After creating new webhook
- Verifying webhook URL

**What it sends:**
- Test text message
- Test embed (like real notification)

**Check Discord to verify both appear**

### `python run.py test-mod <file>`
**Purpose:** Test mod metadata extraction  
**When to use:**
- Mod showing wrong version
- Before uploading new mod
- Troubleshooting specific mod

**Arguments:**
- `<file>` - Path to .zip mod file

**Example:**
```bash
python run.py test-mod ~/Downloads/FS25_NewMod.zip
```

**What it shows:**
- Title, Version, Author
- File size
- Validation checks

## Running Commands

### `python run.py run`
**Purpose:** Run monitor once  
**When to use:**
- Manual check for changes
- After making mod changes
- Testing before scheduling

**What it does:**
1. Connects to server
2. Scans mods folder
3. Compares to last state
4. Sends Discord notification if changes
5. Updates state file

**First run:** Creates baseline (no notification)  
**Future runs:** Detects changes

### `python run.py monitor`
**Purpose:** Alias for `run`  
**Identical to:** `python run.py run`

## Maintenance Commands

### `python run.py status`
**Purpose:** Show configuration status  
**When to use:**
- Verify config is correct
- Check if monitoring is active
- Quick health check

**What it shows:**
- config.py exists?
- Server details (host, port, path)
- mod_state.json exists?
- Number of tracked mods


### `python run.py update`
**Purpose:** Pull latest from GitHub  
**When to use:**
- New version released
- Getting bug fixes
- Before reporting issues

**Requirements:**
- Repository cloned with Git
- Internet connection

**What it does:**
```bash
git pull origin main
```

**After updating:**
1. Test: `python run.py test`
2. Run once: `python run.py run`

### `python run.py clean`
**Purpose:** Remove cache and temp files  
**When to use:**
- Troubleshooting weird errors
- Before committing to Git
- General housekeeping

**What it removes:**
- `__pycache__/` directories
- `.pyc` compiled files
- `.log` files

**What it keeps:**
- `config.py` (your credentials)
- `mod_state.json` (tracking data)
- All source code

### `python run.py help`
**Purpose:** Show available commands  
**When to use:** Forgot a command

**Alternative:** Just run `python run.py` with no arguments

## Alternative: Makefile Commands

**On Mac/Linux/Git Bash:**
```bash
make <command>
```

| Make Command | Equivalent |
|--------------|------------|
| `make help` | `python run.py help` |
| `make setup` | `python run.py setup` |
| `make install` | `python run.py install` |
| `make test` | `python run.py test` |
| `make test-ftp` | `python run.py test-ftp` |
| `make test-discord` | `python run.py test-discord` |
| `make test-mod MOD=file.zip` | `python run.py test-mod file.zip` |
| `make run` | `python run.py run` |
| `make status` | `python run.py status` |
| `make update` | `python run.py update` |
| `make clean` | `python run.py clean` |

## Command Workflows

### First Time Setup Workflow
```bash
# 1. Setup
python run.py setup

# 2. Edit config.py with your credentials
nano config.py

# 3. Test everything
python run.py test

# 4. Run once to create baseline
python run.py run

# 5. Make a test change (add/remove mod)

# 6. Run again to see notification
python run.py run
```

### Daily Usage Workflow
```bash
# Check status
python run.py status

# Run monitor
python run.py run
```

### Troubleshooting Workflow
```bash
# Test all components
python run.py test

# If FTP fails
python run.py test-ftp

# If Discord fails
python run.py test-discord

# Check config
python run.py status

# Try running manually
python run.py run
```

### Update Workflow
```bash
# Pull latest version
python run.py update

# Verify still works
python run.py test

# Run once
python run.py run
```

### Testing New Mod Workflow
```bash
# Before uploading to server
python run.py test-mod ~/Downloads/new_mod.zip

# Check all validations pass ✅

# Upload to server

# Run monitor to detect
python run.py run

# Verify Discord notification
```

## Exit Codes
All commands return standard exit codes:

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error/Failure |

**Use in scripts:**
```bash
if python run.py test; then
    echo "Tests passed!"
    python run.py run
else
    echo "Tests failed!"
    exit 1
fi
```

## Environment Variables
**Optional:** Override config.py with environment variables

```bash
# Override host
export SFTP_HOST="192.168.1.100"
python run.py run

# Override port
export SFTP_PORT=22
python run.py run
```

**Not recommended for normal use** - config.py is easier.

## Command Options

### Global Options
**Currently none.** All configuration via config.py.
**Future options under consideration:**
- `--verbose` - More detailed output
- `--quiet` - Suppress non-error output
- `--config` - Use alternate config file
- `--dry-run` - Test without notifying

## Scheduling Commands

### PythonAnywhere
**Scheduled Task Command:**
```bash
python3 /home/USERNAME/FS25-Mod-Monitor/fs25_mod_monitor.py
```

Or with task runner:
```bash
cd /home/USERNAME/FS25-Mod-Monitor && python3 run.py run
```

---

### Linux/Mac Cron

**Hourly at :00:**
```cron
0 * * * * cd /path/to/FS25-Mod-Monitor && python3 run.py run
```

**Every 30 minutes:**
```cron
*/30 * * * * cd /path/to/FS25-Mod-Monitor && python3 run.py run
```

---

### Windows Task Scheduler
**Action:**
```
Program: python.exe
Arguments: C:\path\to\FS25-Mod-Monitor\run.py run
Start in: C:\path\to\FS25-Mod-Monitor
```

**Trigger:** Daily, repeat every 1 hour

---

## Quick Tips

💡 **Tab completion:** On Mac/Linux, tab-complete commands  
💡 **Command history:** Press ↑ to repeat last command  
💡 **Stop command:** Press Ctrl+C to cancel running command  
💡 **Redirect output:** `python run.py run > output.txt` to save output  
💡 **Run in background:** `nohup python run.py run &` (Linux/Mac)  

## Getting Help

**Command-specific help:**
```bash
# Most commands show usage if run incorrectly
python run.py test-mod
# Shows: Usage: python run.py test-mod <path_to_mod.zip>
```

**Full documentation:**
- [Using Commands](Using-Commands) - Detailed examples
- [Testing Your Setup](Testing-Your-Setup) - Testing guide
- [Common Issues](Common-Issues-and-Solutions) - Troubleshooting

## Quick Reference Card

**Print this for quick lookup:**
```
SETUP:
  setup          First-time setup
  install        Install dependencies

TESTING:
  test           Test everything
  test-ftp       Test FTP only
  test-discord   Test Discord only
  test-mod FILE  Test mod parser

RUNNING:
  run            Run monitor once
  status         Check configuration

MAINTENANCE:
  update         Pull from GitHub
  clean          Remove cache files
  help           Show commands
```

---

**Need more details?** See [Using Commands](Using-Commands) for complete guide with examples and workflows.
