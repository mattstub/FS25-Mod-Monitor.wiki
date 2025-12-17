# Using Commands
The FS25 Mod Monitor includes a task runner that makes common operations simple and consistent across all platforms.

## Quick Command Reference

| Command | What It Does |
|---------|--------------|
| `python run.py setup` | First-time setup (creates config, installs deps) |
| `python run.py test` | Run all tests (FTP + Discord) |
| `python run.py run` | Run the monitor once |
| `python run.py status` | Show current configuration |
| `python run.py update` | Pull latest changes from GitHub |
| `python run.py clean` | Remove cache files |

## Setup Commands

### `python run.py setup`
First-time setup wizard. Run this once after cloning/downloading.

**What it does:**
1. Copies `config.example.py` to `config.py`
2. Installs Python dependencies
3. Shows next steps

**Example:**
```bash
$ python run.py setup

Setting up FS25 Mod Monitor...
✓ Created config.py from template
⚠️  Please edit config.py with your credentials!
Installing dependencies...
✓ Dependencies installed!

✓ Setup complete!
Next steps:
  1. Edit config.py with your server credentials
  2. Run 'python run.py test' to verify connections
  3. Run 'python run.py run' to start monitoring
```

### `python run.py install`
Install or update Python dependencies.

**When to use:**
- After updating the project
- If you get "No module named..." errors
- To ensure all packages are current

**Example:**
```bash
$ python run.py install
Installing dependencies...
✓ Dependencies installed successfully!
```

## Testing Commands

### `python run.py test`
Run ALL tests automatically. This is the easiest way to verify everything works.

**What it tests:**
1. FTP/SFTP connection to your server
2. Discord webhook
3. Shows found mods and validates setup

**Example:**
```bash
$ python run.py test

Running all tests...

Testing FTP/SFTP connection...
✓ Connected to 144.126.153.89 (using FTP)
✓ Can access mods directory!
✓ Found 15 mod files (.zip)

Testing Discord webhook...
✓ Simple message sent successfully!
✓ Embed sent successfully!

✓ All tests complete!
```

### `python run.py test-ftp`
Test ONLY the FTP/SFTP connection.

**When to use:**
- Troubleshooting connection issues
- Verifying server credentials
- Checking mods path is correct

**Example:**
```bash
$ python run.py test-ftp

Testing FTP/SFTP connection...
✓ Connected to 144.126.153.89 (using FTP)
✓ Can access mods directory: /mods
✓ Found 15 mod files (.zip)
```

### `python run.py test-discord`
Test ONLY the Discord webhook.

**When to use:**
- Discord notifications not appearing
- Verifying webhook URL is correct
- Testing after creating new webhook

**Example:**
```bash
$ python run.py test-discord

Testing Discord webhook...
✓ Simple message sent successfully!
✓ Embed sent successfully!
✓ WEBHOOK IS WORKING CORRECTLY!
```

### `python run.py test-mod <file>`
Test parsing of a specific mod file.

**When to use:**
- Mod showing wrong version in Discord
- Verifying mod before uploading to server
- Troubleshooting mod metadata issues

**Example:**
```bash
$ python run.py test-mod ~/Downloads/FS25_NewMod.zip

Testing mod parser...
============================================================
📦 Filename: FS25_NewMod.zip
📏 File Size: 45.23 MB

✅ Title: New Mod Name
✅ Version: 1.0.0.0
✅ Author: Mod Creator

VALIDATION CHECKS:
  ✅ Title extracted successfully
  ✅ Version extracted successfully
  ✅ Author extracted successfully
  ✅ Version is different from descVersion (correct)
```

See [Testing Your Setup](Testing-Your-Setup) for more details.

---

## Running Commands

### `python run.py run`
Run the monitor once - check server and notify Discord if changes detected.

**Example:**
```bash
$ python run.py run

Running FS25 Mod Monitor...

FS25 Mod Monitor - Starting Check
Time: 2024-12-16 03:00:00 PM

✓ Connected to 144.126.153.89 (using FTP)
  Scanning: FS25_Mod1.zip
  Scanning: FS25_Mod2.zip
  ...
✓ Found 15 mods

✓ Detected 1 change(s)
  - ADDED: FS25_NewMod.zip

✓ Discord notification sent (1 changes)
✓ Connection closed

Check Complete
```

### `python run.py monitor`
Alias for `run` - does exactly the same thing.

## Maintenance Commands

### `python run.py status`
Show current configuration and monitoring status.

**Example:**
```bash
$ python run.py status

FS25 Mod Monitor - Configuration Status
========================================

✓ config.py exists
  Host: 144.126.153.89
  Port: 21
  Path: /mods

✓ mod_state.json exists (monitoring active)
  Tracking 15 mods
```

### `python run.py update`
Pull latest changes from GitHub (if you cloned with Git).

**When to use:**
- After a new version is released
- To get bug fixes and new features
- Before reporting an issue (ensure you're on latest)

**Example:**
```bash
$ python run.py update

Pulling latest changes from GitHub...
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (5/5), done.
Receiving objects: 100% (5/5), done.

✓ Updated to latest version!
Run 'python run.py run' to use the updated version
```

**After updating:**
```bash
# Test to make sure everything still works
python run.py test

# Run once to verify
python run.py run
```

### `python run.py clean`
Remove cache files and temporary data.

**What it removes:**
- `__pycache__/` directories
- `.pyc` compiled Python files
- `.log` files

**Does NOT remove:**
- `config.py` (your credentials)
- `mod_state.json` (your tracking data)

**When to use:**
- Troubleshooting weird errors
- Before committing to Git
- General housekeeping

**Example:**
```bash
$ python run.py clean

Cleaning up...
  Removed: __pycache__
  Removed: test.pyc
✓ Cleaned 2 items!
```

## Alternative: Makefile (Mac/Linux/Git Bash)
If you prefer, you can use `make` instead of `python run.py`:

```bash
make setup          # Same as: python run.py setup
make test           # Same as: python run.py test
make run            # Same as: python run.py run
make update         # Same as: python run.py update
make status         # Same as: python run.py status
```

**Show all commands:**
```bash
make help
```

> 💡 **Tip:** Both methods do the same thing - use whichever you prefer!

---

## Command Workflows

### Daily Usage
```bash
# Check if everything is working
python run.py status

# Run the monitor
python run.py run
```

### After Mod Changes
```bash
# Someone uploaded/removed mods, check now
python run.py run

# Notification should appear in Discord
```

### Troubleshooting
```bash
# Test everything
python run.py test

# Just test connection
python run.py test-ftp

# Just test Discord
python run.py test-discord

# Check configuration
python run.py status
```

### Updating the Monitor
```bash
# Pull latest version
python run.py update

# Verify it works
python run.py test

# Run once
python run.py run
```

### Testing New Mods
```bash
# Before uploading to server, test locally
python run.py test-mod ~/Downloads/new_mod.zip

# If all checks pass ✅, upload to server
```

## Getting Help

### Show available commands
```bash
python run.py help
```

or just:
```bash
python run.py
```

### Command-specific help
Most commands show usage if run incorrectly:

```bash
$ python run.py test-mod

Usage: python run.py test-mod <path_to_mod.zip>

Example:
  python run.py test-mod ./mods/FS25_SomeMod.zip
```

---

## Next Steps

- **Automate monitoring:** [Scheduling & Automation](Scheduling-and-Automation)
- **Customize config:** [Configuration Options](Configuration-Options)
- **Troubleshoot issues:** [Testing Your Setup](Testing-Your-Setup)
- **Full command list:** [Command Reference](Command-Reference)

## Quick Tips
💡 **Tab completion:** On Mac/Linux, you can often tab-complete commands  
💡 **Copy/paste:** Right-click in terminal to paste commands  
💡 **History:** Press ↑ arrow to repeat previous commands  
💡 **Interrupting:** Press Ctrl+C to stop a running command  

**Need more details?** See the [Command Reference](Command-Reference) →
