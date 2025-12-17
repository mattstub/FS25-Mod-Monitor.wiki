# Configuration Options
Complete reference for all configuration settings in `config.py`.

## Overview
The monitor is configured through `config.py`, which contains all server credentials, paths, and settings.

**Location:** `config.py` in project root directory
**Template:** `config.example.py` (safe to commit to Git)
**Security:** `config.py` is gitignored (never committed)

## Quick Start

### Creating Your Config
```bash
# Copy template
cp config.example.py config.py

# Edit with your settings
nano config.py
```

### Minimal Configuration
**Required settings:**
```python
# Server connection
SFTP_HOST = "your.server.ip"
SFTP_PORT = 21
SFTP_USERNAME = "your_username"
SFTP_PASSWORD = "your_password"
SFTP_MODS_PATH = "/mods"

# Discord webhook
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."
```

## Server Connection Settings

### SFTP_HOST
**Purpose:** Server IP address or hostname
**Type:** String
**Required:** Yes
**Examples:**
```python
# IP address (most common with G-Portal)
SFTP_HOST = "144.126.153.89"

# Hostname
SFTP_HOST = "fs25.your-server.com"

# Domain name
SFTP_HOST = "server.example.com"
```

**Where to find:**
- G-Portal: Server settings → FTP Access → "Server/Host"
- Nitrado: Server → FTP → "Server Address"

**Common issues:**
- ❌ `SFTP_HOST = "ftp://144.126.153.89"` - Don't include protocol
- ❌ `SFTP_HOST = "144.126.153.89:21"` - Don't include port
- ✅ `SFTP_HOST = "144.126.153.89"` - Just IP or hostname

### SFTP_PORT
**Purpose:** Server port number
**Type:** Integer
**Required:** Yes
**Default:** 21 (FTP) or 22 (SFTP)
**Examples:**
```python
# FTP (most common for G-Portal)
SFTP_PORT = 21

# SFTP (if your server supports it)
SFTP_PORT = 22

# Custom port
SFTP_PORT = 2121
```

**Protocol detection:**
- Port 21 → Monitor tries FTP
- Port 22 → Monitor tries SFTP
- Other → Monitor tries both

**Common issues:**
- Most G-Portal servers use **port 21 (FTP)**, not 22 (SFTP)
- If you get "bad authentication type" error, try port 21


### SFTP_USERNAME
**Purpose:** FTP/SFTP username
**Type:** String
**Required:** Yes
**Examples:**
```python
# G-Portal format
SFTP_USERNAME = "g123456"

# Nitrado format
SFTP_USERNAME = "ni12345_1"

# Custom server
SFTP_USERNAME = "fs25user"
```

**Where to find:**
- G-Portal: FTP Access section
- Nitrado: FTP settings
- Self-hosted: Your server admin provides

**Common issues:**
- ❌ Extra spaces: `SFTP_USERNAME = " g123456 "`
- ❌ Wrong quotes: `SFTP_USERNAME = "g123456'`
- ✅ Exact match: `SFTP_USERNAME = "g123456"`

### SFTP_PASSWORD
**Purpose:** FTP/SFTP password
**Type:** String
**Required:** Yes (unless using SSH keys)
**Examples:**
```python
# Simple password
SFTP_PASSWORD = "MyPassword123"

# Password with special characters
SFTP_PASSWORD = "Pass@word!2024"

# Password with quotes (escape them)
SFTP_PASSWORD = "Pass\"word"  # For: Pass"word
SFTP_PASSWORD = 'Pass"word'   # Or use single quotes
```

**Where to find:**
- G-Portal: FTP Access → Show password
- Nitrado: FTP settings
- Self-hosted: Your password or SSH key

**Security tips:**
- ✅ Use strong password
- ✅ config.py is gitignored (safe)
- ✅ Consider FTP-specific password (not main account)
- ❌ Never commit config.py to Git
- ❌ Never share config.py publicly

**Special characters:**
```python
# If password has backslash
SFTP_PASSWORD = "Pass\\word"  # For: Pass\word

# If password has quotes
SFTP_PASSWORD = "Pass\"word"  # For: Pass"word
SFTP_PASSWORD = 'Pass"word'   # Alternative

# If password has both quote types
SFTP_PASSWORD = """Pass"word'123"""  # Triple quotes
```

### SFTP_MODS_PATH
**Purpose:** Path to mods folder on server
**Type:** String
**Required:** Yes
**Examples:**
```python
# Most common (G-Portal)
SFTP_MODS_PATH = "/mods"

# Some servers
SFTP_MODS_PATH = "/FS25/mods"
SFTP_MODS_PATH = "/server/mods"
SFTP_MODS_PATH = "/home/username/mods"

# Relative path (rare)
SFTP_MODS_PATH = "mods"
```

**How to find:**
1. Connect with FileZilla
2. Navigate to mods folder
3. Note the full path shown in "Remote site" field
4. Use that exact path

**Path rules:**
- Start with `/` for absolute path
- No trailing slash
- Case-sensitive on Linux servers
- Use forward slashes `/` (not backslashes `\`)

**Common issues:**
```python
# ❌ Wrong path
SFTP_MODS_PATH = "/Mods"  # Case-sensitive, might not exist

# ❌ Trailing slash
SFTP_MODS_PATH = "/mods/"  # Remove trailing slash

# ❌ Backslashes
SFTP_MODS_PATH = "\\mods"  # Use forward slashes

# ✅ Correct
SFTP_MODS_PATH = "/mods"
```

## Discord Settings

### DISCORD_WEBHOOK_URL
**Purpose:** Discord webhook URL for notifications
**Type:** String
**Required:** Yes
**Format:**
```python
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/1234567890/AbCdEfGhIjKlMnOpQrStUvWxYz-1234567890AbCdEfGhIjKlMnOpQrStUvWxYz"
```

**How to create webhook:**

1. **Open Discord**
2. **Right-click channel** where you want notifications
3. **Edit Channel** → **Integrations** → **Webhooks**
4. **New Webhook** or **Create Webhook**
5. **Customize webhook:**
   - Name: "FS25 Mod Monitor"
   - Avatar: (optional)
6. **Copy Webhook URL**
7. **Paste into config.py**

**URL structure:**
```
https://discord.com/api/webhooks/[WEBHOOK_ID]/[WEBHOOK_TOKEN]
                                  ^^^^^^^^^^^^  ^^^^^^^^^^^^^^^
                                  Numbers       Random string
```

**Security:**
- ⚠️ Anyone with URL can post to your channel
- ✅ Keep config.py private
- ❌ Don't share webhook URL publicly
- ✅ Can regenerate webhook if compromised

**Common issues:**
```python
# ❌ Incomplete URL
DISCORD_WEBHOOK_URL = "https://discord.com/webhooks/..."

# ❌ Missing /api/
DISCORD_WEBHOOK_URL = "https://discord.com/webhooks/1234567890/..."

# ✅ Complete URL
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/1234567890/..."
```

**Testing:**
```bash
python run.py test-discord
# Check Discord for test messages
```

## State Management

### STATE_FILE
**Purpose:** File to track mod state between runs
**Type:** String
**Required:** No (has default)
**Default:** `"mod_state.json"`
**Examples:**
```python
# Default (recommended)
STATE_FILE = "mod_state.json"

# Custom name
STATE_FILE = "my_server_state.json"

# Full path
STATE_FILE = "/home/user/fs25/mod_state.json"

# Per-server state (for multiple servers)
STATE_FILE = "state_server1.json"
```

**What it stores:**
```json
{
  "FS25_ModName.zip": {
    "title": "Mod Display Name",
    "version": "1.0.0.0",
    "author": "Mod Creator",
    "filesize": 12345678
  }
}
```

**When to change:**
- Running multiple monitors (different servers)
- Want to store state in specific location
- Testing (use separate state file)

**When to delete:**
- Resetting baseline
- Corrupted file
- Switching servers

**Important:**
- ⚠️ Deleting causes all mods to be reported as "ADDED" on next run
- ✅ Automatically created on first run
- ✅ Gitignored (not committed)

## Configuration Examples

### Example 1: G-Portal Server
```python
# G-Portal FS25 Server Configuration

# Server Connection (use FTP, not SFTP)
SFTP_HOST = "144.126.153.89"
SFTP_PORT = 21
SFTP_USERNAME = "g123456"
SFTP_PASSWORD = "YourPasswordHere"
SFTP_MODS_PATH = "/mods"

# Discord Notifications
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/1234567890/AbCdEfGh..."

# State File (default)
STATE_FILE = "mod_state.json"
```

### Example 2: Self-Hosted Server
```python
# Self-Hosted Server Configuration

# Server Connection (SFTP with SSH)
SFTP_HOST = "myserver.example.com"
SFTP_PORT = 22
SFTP_USERNAME = "fs25admin"
SFTP_PASSWORD = "SecurePassword123!"
SFTP_MODS_PATH = "/home/fs25/server/mods"

# Discord Notifications
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/9876543210/XyZaBc..."

# State File
STATE_FILE = "mod_state.json"
```

### Example 3: Testing Configuration
```python
# Testing Configuration

# Test Server
SFTP_HOST = "test.server.local"
SFTP_PORT = 21
SFTP_USERNAME = "testuser"
SFTP_PASSWORD = "testpass"
SFTP_MODS_PATH = "/test_mods"

# Discord Test Channel
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/TEST/TEST..."

# Separate state file for testing
STATE_FILE = "test_state.json"
```

## Verifying Your Configuration

### Test All Settings
```bash
# Test everything at once
python run.py test

# Expected output:
# ✓ Connected to [your server]
# ✓ Can access mods directory
# ✓ Found X mods
# ✓ Discord test sent successfully
```

### Test Individual Components
```bash
# Test server connection only
python run.py test-ftp

# Test Discord webhook only
python run.py test-discord

# View current configuration
python run.py status
```

### Common Configuration Issues
**Connection fails:**
```python
# Check these settings:
SFTP_HOST = "..."    # Correct IP/hostname?
SFTP_PORT = 21       # Correct port? (21 for FTP, 22 for SFTP)
SFTP_USERNAME = "..."  # Correct username?
SFTP_PASSWORD = "..."  # Correct password? No typos?
```

**Discord notifications fail:**
```python
# Check webhook URL:
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."
# Must start with https://discord.com/api/webhooks/
# Must include webhook ID and token
# Must not have been deleted in Discord
```

**Found 0 mods:**
```python
# Check path:
SFTP_MODS_PATH = "/mods"
# Use FileZilla to verify correct path
# Check case sensitivity (Linux servers)
# Ensure path has .zip files
```

## Security Best Practices

### Do's ✅
**Configuration:**
- ✅ Use strong passwords
- ✅ Keep config.py private
- ✅ Use FTP-specific password (not main account)
- ✅ Verify config.py is in .gitignore
- ✅ Use environment variables for CI/CD

**Credentials:**
- ✅ Store credentials only in config.py
- ✅ Never hardcode in main script
- ✅ Consider SSH keys instead of passwords (if supported)
- ✅ Rotate passwords periodically

**Discord:**
- ✅ Use dedicated webhook per monitor
- ✅ Regenerate webhook if compromised
- ✅ Limit webhook to specific channel

### Don'ts ❌
**Never:**
- ❌ Commit config.py to Git
- ❌ Share config.py publicly
- ❌ Post config.py in issues/discussions
- ❌ Include credentials in screenshots
- ❌ Hardcode credentials in scripts
- ❌ Share Discord webhook URLs

**Avoid:**
- ❌ Using main account password
- ❌ Same password across services
- ❌ Weak passwords
- ❌ Plain text credentials in documentation

## Configuration Checklist
Before running the monitor:
- [ ] config.py exists (copied from config.example.py)
- [ ] SFTP_HOST is correct
- [ ] SFTP_PORT is correct (usually 21 for G-Portal)
- [ ] SFTP_USERNAME is correct (no spaces)
- [ ] SFTP_PASSWORD is correct (no typos)
- [ ] SFTP_MODS_PATH is correct (verified with FileZilla)
- [ ] DISCORD_WEBHOOK_URL is complete and correct
- [ ] STATE_FILE is set (or using default)
- [ ] Tested with `python run.py test`
- [ ] All tests pass ✅

## Troubleshooting

### Configuration Not Found
**Error:** `config.py not found`
**Solution:**
```bash
# Create config
cp config.example.py config.py

# Or run setup
python run.py setup
```

### Syntax Errors
**Error:** `SyntaxError` or `NameError`
**Cause:** Invalid Python syntax in config.py
**Common mistakes:**
```python
# ❌ Missing quotes
SFTP_HOST = 144.126.153.89  

# ✅ Add quotes
SFTP_HOST = "144.126.153.89"

# ❌ Unmatched quotes
SFTP_USERNAME = "g123456'

# ✅ Match quotes
SFTP_USERNAME = "g123456"

# ❌ Unescaped special characters
SFTP_PASSWORD = "Pass"word"

# ✅ Escape or use different quotes
SFTP_PASSWORD = "Pass\"word"
SFTP_PASSWORD = 'Pass"word'
```

### Import Errors
**Error:** `ImportError: cannot import name 'SFTP_HOST'`
**Cause:** Missing or misspelled setting in config.py
**Solution:**
```bash
# Compare with template
diff config.py config.example.py

# Or recreate from template
cp config.example.py config.py
# Re-enter your credentials
```

## Next Steps

- **Configure your monitor:** Edit config.py with your settings
- **Test configuration:** [Testing Your Setup](Testing-Your-Setup)
- **Run first check:** [Your First Run](Your-First-Run)
- **Troubleshoot issues:** [Common Issues](Common-Issues-and-Solutions)
- **Automate monitoring:** [Scheduling & Automation](Scheduling-and-Automation)

**Need help with configuration?** See [Common Issues & Solutions](Common-Issues-and-Solutions) or [FAQ](FAQ)
