# Common Issues & Solutions
Quick solutions to frequently encountered problems with the FS25 Mod Monitor.

## 🔍 Quick Troubleshooting

**Start here:** Run the diagnostic commands to identify the issue:
```bash
# Test everything at once
python run.py test

# Check configuration
python run.py status

# Test specific components
python run.py test-ftp        # FTP/SFTP connection
python run.py test-discord    # Discord webhook
```

## Installation & Setup Issues

### "config.py not found"
**Symptom:** Error when running any command
**Cause:** Haven't created config.py file yet
**Solution:**
```bash
# Run setup to create config.py
python run.py setup

# Or manually copy
cp config.example.py config.py

# Then edit with your credentials
nano config.py
```

### "No module named 'paramiko'" or other import errors
**Symptom:** Python can't find required packages
**Cause:** Dependencies not installed
**Solution:**
```bash
# Install all dependencies
python run.py install

# Or manually
pip install -r requirements.txt

# On some systems, use pip3
pip3 install -r requirements.txt
```

**Still not working?**
```bash
# Try with --user flag
pip install --user -r requirements.txt

# Or use virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### "python: command not found"
**Symptom:** Terminal doesn't recognize `python` command
**Cause:** Python not installed or not in PATH
**Solution:**

**Windows:**
```cmd
# Try python3 instead
python3 run.py test

# Or use py launcher
py run.py test
```

**Mac/Linux:**
```bash
# Use python3
python3 run.py test

# Check if Python is installed
which python3
python3 --version
```

**If Python not installed:**
- Windows: Download from [python.org](https://www.python.org/downloads/)
- Mac: `brew install python3`
- Linux: `sudo apt install python3 python3-pip`

## Connection Issues

### "Connection refused" (FTP/SFTP)
**Symptom:** Can't connect to server
**Possible causes and solutions:**

**1. Wrong host or port**
```python
# In config.py, verify:
SFTP_HOST = "144.126.153.89"  # Your actual server IP
SFTP_PORT = 21                 # 21 for FTP, 22 for SFTP
```

**2. Server is down**
```bash
# Test if server is reachable
ping 144.126.153.89

# Check server status in G-Portal
```

**3. Firewall blocking connection**
```bash
# Try from FileZilla first to verify credentials work
# If FileZilla works but script doesn't, likely a Python/firewall issue
```

**4. Wrong protocol (FTP vs SFTP)**
```python
# Most G-Portal servers use FTP (port 21), not SFTP
SFTP_PORT = 21  # Change from 22 to 21
```

### "Bad authentication type; allowed types: ['publickey']"
**Symptom:** SSH error about authentication
**Cause:** Server requires SSH keys, not password (rare for G-Portal)
**Solution:**

**If G-Portal confirms SSH-only:**
1. Contact G-Portal support
2. Ask them to enable password authentication
3. Or ask how to add SSH public key

**More likely:** You're using wrong port
```python
# Change to FTP instead of SFTP
SFTP_PORT = 21  # Not 22
```

### "Authentication failed"
**Symptom:** Wrong username or password
**Solutions:**

**1. Verify credentials in G-Portal**
- Log into G-Portal
- Go to your FS25 server
- Find FTP Access section
- Copy username and password exactly

**2. Check for typos in config.py**
```python
# Common mistakes:
SFTP_USERNAME = "g123456"    # Correct
SFTP_USERNAME = " g123456"   # ❌ Extra space
SFTP_USERNAME = "g123456 "   # ❌ Trailing space

SFTP_PASSWORD = "Pass123!"   # Correct  
SFTP_PASSWORD = "Pass123! "  # ❌ Trailing space
```

**3. Special characters in password**
```python
# If password has quotes, escape them:
SFTP_PASSWORD = "Pass\"123"  # For password: Pass"123
SFTP_PASSWORD = 'Pass"123'   # Or use single quotes
```

**4. Password changed in G-Portal**
```python
# If you reset password in G-Portal, update config.py
```

### "Directory not found" or "Found 0 mods"
**Symptom:** Can connect but can't find mods folder
**Solutions:**

**1. Wrong mods path**
```bash
# Use FileZilla to browse and find correct path
# Common paths:
/mods
/FS25/mods
/server/mods
/home/[username]/mods
```

```python
# Update in config.py
SFTP_MODS_PATH = "/mods"  # Use actual path from FileZilla
```

**2. Mods folder is empty**
```bash
# Check via FileZilla if mods actually exist
# Script correctly reports 0 mods if folder is empty
```

**3. Case sensitivity (Linux servers)**
```python
# Linux is case-sensitive
SFTP_MODS_PATH = "/mods"    # ✅ Correct
SFTP_MODS_PATH = "/Mods"    # ❌ Might not exist
SFTP_MODS_PATH = "/MODS"    # ❌ Different folder
```

## Discord Issues

### "Discord notification failed: 400"
**Symptom:** Discord returns error 400
**Causes and solutions:**

**1. Invalid webhook URL**
```python
# Check webhook URL in config.py
# Must start with: https://discord.com/api/webhooks/
# Must be very long (100+ characters)

# Wrong format:
DISCORD_WEBHOOK_URL = "https://discord.com/webhooks/123"  # ❌ Missing /api/

# Correct format:
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/1234567890/AbCdEfGhIj..."
```

**2. Webhook was deleted**
```bash
# Create new webhook in Discord:
# Right-click channel → Edit Channel
# Integrations → Webhooks → New Webhook
# Copy new URL to config.py
```

**3. Incomplete webhook URL**
```python
# Make sure you copied the ENTIRE URL
# Should end with long random string
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/1234567890/AbC..."  # ❌ Truncated
```

**4. Special characters in mod metadata**
```bash
# Test the specific mod causing issues
python run.py test-mod /path/to/problem_mod.zip

# If mod has unusual characters, report as bug
```

### "Discord notification failed: 404"
**Symptom:** Webhook not found
**Cause:** Webhook was deleted in Discord
**Solution:**
```bash
# 1. Check Discord webhook still exists:
#    Server Settings → Integrations → Webhooks

# 2. If deleted, create new one:
#    Right-click channel → Edit Channel
#    Integrations → Webhooks → New Webhook
#    Copy Webhook URL

# 3. Update config.py with new URL
```

### Discord notifications not appearing
**Symptom:** No errors, but no Discord messages
**Causes and solutions:**

**1. Script isn't detecting changes**
```bash
# Run manually and check output
python run.py run

# Look for:
✓ Detected X change(s)  # Should see this if changes exist
✓ No changes detected   # This means nothing changed (correct)
```

**2. First run (baseline creation)**
```bash
# First run creates baseline, doesn't notify
# This is normal - make a change and run again
```

**3. Discord notifications muted**
```bash
# Check Discord notification settings for that channel
# Make sure channel isn't muted
```

**4. Wrong Discord channel**
```bash
# Verify webhook is for the channel you're watching
# Check other channels in your server
```

**5. Test webhook directly**
```bash
python run.py test-discord

# Should see test messages in Discord
# If test works but real notifications don't, check monitor output
```

## Mod Parsing Issues

### Version shows "98" instead of mod version
**Symptom:** Discord shows version as "98"
**Cause:** Parser bug (fixed in v2.1.1+) or malformed modDesc.xml
**Solutions:**

**1. Update to latest version**
```bash
# Pull latest changes
python run.py update

# Or manually update fs25_mod_monitor.py from GitHub
```

**2. Test the specific mod**
```bash
python run.py test-mod /path/to/problem_mod.zip

# Check validation section:
# ❌ WARNING: Version matches descVersion - likely parsing bug!
# ✅ Version is different from descVersion (correct)
```

**3. Check if mod has version tag**
```bash
# Extract and check modDesc.xml
unzip -p mod.zip modDesc.xml | grep -A 2 "<version>"

# Should see: <version>1.0.0.0</version>
# If missing, mod is poorly packaged
```

### Title shows filename instead of mod name
**Symptom:** Discord shows "FS25_ModName" instead of "Mod Display Name"
**Cause:** Mod's modDesc.xml missing `<title>` tag

**This is not critical - mod will still work, just displays filename**

**To verify:**
```bash
python run.py test-mod /path/to/mod.zip

# Check output:
Title: FS25_ModName  # Using filename (no <title> tag)
# vs
Title: My Awesome Mod  # Extracted from <title> tag
```

**Solution:** Contact mod creator to add proper title tag, or accept filename display

### "modDesc.xml not found in zip"
**Symptom:** Can't parse mod file
**Causes:**

**1. Not a valid FS25 mod**
```bash
# Verify file is actually a mod
unzip -l mod.zip | head

# Should see modDesc.xml in the list
```

**2. Corrupted download**
```bash
# Re-download the mod
# Test zip integrity:
unzip -t mod.zip
```

**3. ModDesc.xml in subdirectory (unusual)**
```bash
# Script should handle this, but if not:
unzip -l mod.zip | grep -i moddesc

# If in subdirectory, may be unusual mod structure
```

## Monitoring & Scheduling Issues

### Monitor runs but doesn't detect changes
**Symptom:** Made changes but no notification
**Causes and solutions:**

**1. Verify change was actually made**
```bash
# Check via FileZilla that mod was uploaded/removed
# Verify it's in the correct mods folder
```

**2. Check monitor actually ran**
```bash
# Look at scheduled task logs (PythonAnywhere/cron)
# Or run manually:
python run.py run

# Should see:
✓ Detected 1 change(s)
  - ADDED: ModName.zip
```

**3. mod_state.json was deleted**
```bash
# If state file was deleted, monitor treats all mods as new
# After one run, it rebuilds baseline and works normally
```

**4. Filename changed without content change**
```bash
# If you renamed the mod file, monitor sees it as:
# - REMOVED: OldName.zip
# - ADDED: NewName.zip

# This is correct behavior
```

### Duplicate notifications for same mods
**Symptom:** Every run shows all mods as "ADDED"
**Cause:** mod_state.json being deleted between runs
**Solutions:**

**1. Don't delete mod_state.json**
```bash
# This file tracks changes - deleting it causes re-baseline
# Only delete if intentionally resetting
```

**2. Check file permissions**
```bash
# Ensure monitor can write to current directory
ls -la mod_state.json

# Should be writable
```

**3. Running from different directories**
```bash
# Always run from same directory
cd ~/FS25-Mod-Monitor
python run.py run

# Not:
cd /tmp
python ~/FS25-Mod-Monitor/fs25_mod_monitor.py  # Creates state file in /tmp
```

### Scheduled task not running
**Symptom:** Monitor never runs automatically

**PythonAnywhere:**

**1. Free account limitation**
```bash
# Free accounts: Only 1 scheduled task per day
# Solution: Upgrade to $5/month for hourly tasks
```

**2. Task not configured correctly**
```bash
# Check Tasks tab
# Command should be: python3 /home/USERNAME/FS25-Mod-Monitor/fs25_mod_monitor.py
# Hour: blank (for every hour)
# Minute: 0
```

**3. Check task log**
```bash
# PythonAnywhere Tasks tab → View log
# Look for errors in execution
```

**Local Machine (cron/Task Scheduler):**

**Linux/Mac cron:**
```bash
# Check crontab
crontab -l

# Should see entry like:
0 * * * * cd /path/to/FS25-Mod-Monitor && python3 run.py run

# Check cron logs
grep CRON /var/log/syslog  # Linux
```

**Windows Task Scheduler:**
```bash
# Open Task Scheduler
# Find FS25 task
# Check "Last Run Result"
# Check "History" tab for errors
```

## Performance Issues

### Script runs very slowly
**Symptom:** Takes several minutes to complete
**Causes:**

**1. Many mods on server**
```bash
# Each mod must be downloaded and parsed
# 100+ mods = several minutes
# This is normal, consider reducing check frequency
```

**2. Large mod files**
```bash
# Downloading 200MB mods over FTP takes time
# Script only downloads modDesc.xml (tiny), not whole mod
# If slow, likely network/server issue
```

**3. Slow FTP server**
```bash
# G-Portal servers vary in speed
# Try during off-peak hours
# Consider reducing monitoring frequency
```

**Solution: Reduce monitoring frequency**
```bash
# Instead of hourly, check every 2-3 hours
# Edit scheduled task to run less often
```

### "Connection timeout"
**Symptom:** Script hangs or times out
**Solutions:**

**1. Check internet connection**
```bash
# Verify you can reach server
ping [server-ip]

# Test FTP manually with FileZilla
```

**2. Server is slow/overloaded**
```bash
# Try again later
# Or increase timeout (advanced - requires code edit)
```

**3. Firewall/proxy issues**
```bash
# If behind corporate firewall, may block FTP
# Try from different network
```

## Platform-Specific Issues

### PythonAnywhere: "Read-only file system"
**Symptom:** Can't write files
**Cause:** Trying to write outside home directory
**Solution:**
```bash
# Only write to /home/YOUR_USERNAME/
# State file should be in project directory
cd ~/FS25-Mod-Monitor
python3 run.py run
```

### Windows: "Permission denied"
**Symptom:** Can't run scripts
**Solution:**
```cmd
# Run Command Prompt as Administrator
# Or check file isn't marked read-only:
# Right-click file → Properties → Uncheck "Read-only"
```

### Mac: "python: command not found"
**Symptom:** Mac doesn't recognize python command
**Solution:**
```bash
# Use python3 instead
python3 run.py test

# Or install Python
brew install python3
```

## Data Issues

### Want to reset/rebuild baseline
**Symptom:** mod_state.json has wrong data
**Solution:**
```bash
# Delete state file
rm mod_state.json

# Or on Windows:
del mod_state.json

# Run monitor to rebuild
python run.py run

# First run will create new baseline
# Next run will detect actual changes
```

### Lost tracking history
**Symptom:** Accidentally deleted mod_state.json
**Solution:**
```bash
# Unfortunately, history is lost
# Just rebuild baseline:
python run.py run

# Monitor will work normally going forward
```

## Still Having Issues?

### 1. Collect Information
```bash
# Get version info
python --version
python run.py status

# Test all components
python run.py test > test_output.txt

# Run monitor manually
python run.py run > run_output.txt
```

### 2. Check Documentation
- [Installation & Setup](Installation-and-Setup) - Setup steps
- [Testing Your Setup](Testing-Your-Setup) - Detailed testing
- [FAQ](FAQ) - Quick questions

### 3. Search Existing Issues
- [GitHub Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)
- Someone may have had same problem

### 4. Create New Issue
**Include:**
- What you tried to do
- What happened (error messages)
- Output from test/run commands
- Your platform (Windows/Mac/Linux/PythonAnywhere)
- Python version
**Don't include:**
- Your actual passwords/credentials
- Your Discord webhook URL

## Quick Fixes Checklist
Run through this checklist for most issues:
- [ ] `python run.py test` - Do all tests pass?
- [ ] `python run.py status` - Is config correct?
- [ ] config.py exists with real credentials?
- [ ] Dependencies installed? (`python run.py install`)
- [ ] Server online and reachable?
- [ ] Discord webhook still exists?
- [ ] Running from correct directory?
- [ ] mod_state.json not deleted repeatedly?
- [ ] Using correct Python version? (3.7+)
- [ ] Updated to latest version? (`python run.py update`)

## Prevention Tips

**Avoid common issues:**
✅ Always run from project directory  
✅ Don't delete mod_state.json unless resetting  
✅ Test after any config changes  
✅ Keep monitor updated  
✅ Use `python run.py test` before going live  
✅ Check Discord webhook hasn't been deleted  
✅ Document your SFTP_MODS_PATH somewhere safe  

**Found a solution not listed here?** Please contribute via [GitHub Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues) or [Pull Request](https://github.com/mattstub/FS25-Mod-Monitor/pulls)!
