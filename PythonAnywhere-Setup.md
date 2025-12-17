# PythonAnywhere Setup
Complete guide for setting up 24/7 cloud monitoring with PythonAnywhere.

## Overview

**PythonAnywhere** is a cloud platform that hosts Python applications.

**Why PythonAnywhere?**
- ✅ No hardware needed
- ✅ 24/7 operation in the cloud
- ✅ Easy setup and maintenance
- ✅ Web-based management
- ✅ Automatic updates via Git

**Cost:** $5/month (Hacker plan) for hourly scheduled tasks


## Prerequisites

Before you begin:
- [ ] PythonAnywhere account (we'll create this)
- [ ] G-Portal FTP credentials
- [ ] Discord webhook URL
- [ ] GitHub account (optional but recommended)

## Step 1: Create PythonAnywhere Account

### Sign Up
1. Go to [pythonanywhere.com](https://www.pythonanywhere.com)
2. Click **Pricing & signup**
3. Click **Create a Beginner account** (free)
4. Enter:
   - Username (remember this!)
   - Email
   - Password
5. Verify email

### Upgrade to Hacker Plan

**Why upgrade?**
- Free account: Only 1 scheduled task per day
- Hacker plan: Unlimited hourly tasks

**How to upgrade:**
1. Dashboard → **Account**
2. Click **Upgrade account**
3. Select **Hacker plan** ($5/month)
4. Enter payment details
5. Confirm upgrade


## Step 2: Upload the Monitor

### Option A: Clone from GitHub (Recommended)

**Open Bash Console:**
1. Dashboard → **Consoles**
2. Click **Bash**

**Clone repository:**
```bash
# Navigate to home directory
cd ~

# Clone the repository
git clone https://github.com/mattstub/FS25-Mod-Monitor.git

# Navigate into directory
cd FS25-Mod-Monitor

# Verify files
ls -la
```

**Expected output:**
```
config.example.py
fs25_mod_monitor.py
run.py
requirements.txt
...
```

### Option B: Upload Files Manually

**If you don't use Git:**

1. **Download project:**
   - Go to [GitHub repository](https://github.com/mattstub/FS25-Mod-Monitor)
   - Click **Code** → **Download ZIP**
   - Extract on your computer

2. **Upload to PythonAnywhere:**
   - Dashboard → **Files**
   - Click **Upload a file**
   - Select and upload each file:
     - `fs25_mod_monitor.py`
     - `run.py`
     - `config.example.py`
     - `requirements.txt`
     - `test_connection.py`
     - `test_discord.py`
     - `test_mod_parser.py`
     - (and any other files)

3. **Create directory structure:**
   - Click **New directory** → `FS25-Mod-Monitor`
   - Move all uploaded files into this directory

## Step 3: Install Dependencies

**In Bash console:**

```bash
# Navigate to project directory
cd ~/FS25-Mod-Monitor

# Install dependencies
pip3 install --user -r requirements.txt
```

**Expected output:**
```
Successfully installed paramiko-3.4.0 requests-2.31.0
```

**Verify installation:**
```bash
pip3 list | grep -E "paramiko|requests"
```

Should show:
```
paramiko    3.4.0
requests    2.31.0
```

## Step 4: Configure the Monitor

### Create Configuration File
**In Bash console:**
```bash
# Copy template
cp config.example.py config.py

# Edit with nano
nano config.py
```

**Or use web editor:**
1. Dashboard → **Files**
2. Navigate to `FS25-Mod-Monitor`
3. Click `config.py` (or create if doesn't exist)
4. Edit in browser

### Add Your Credentials
```python
# Server Connection
SFTP_HOST = "144.126.153.89"        # Your G-Portal server IP
SFTP_PORT = 21                       # 21 for FTP (most common)
SFTP_USERNAME = "g123456"           # Your FTP username
SFTP_PASSWORD = "YourPasswordHere"  # Your FTP password
SFTP_MODS_PATH = "/mods"            # Path to mods folder

# Discord Webhook
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/YOUR_WEBHOOK_HERE"

# State File (default is fine)
STATE_FILE = "mod_state.json"
```

**Save:**
- **Nano:** Ctrl+O, Enter, Ctrl+X
- **Web editor:** Click **Save**

## Step 5: Test Everything

**In Bash console:**
```bash
cd ~/FS25-Mod-Monitor

# Test all components
python3 run.py test
```

**Expected output:**
```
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

**If tests fail:**
- Check credentials in config.py
- Verify server is online
- See [Common Issues](Common-Issues-and-Solutions)

**Run monitor once:**
```bash
python3 run.py run
```

**Expected output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89 (using FTP)
  Scanning: FS25_Mod1.zip
  Scanning: FS25_Mod2.zip
  ...
✓ Found 15 mods
✓ No changes detected (first run - baseline created)
```

**First run:** Creates baseline, no Discord notification (normal)

## Step 6: Schedule Automatic Monitoring

### Create Scheduled Task
1. **Dashboard → Tasks**
2. **Scroll to "Schedule a new task"**
3. **Fill in details:**

| Field | Value |
|-------|-------|
| **Command** | `cd /home/YOUR_USERNAME/FS25-Mod-Monitor && python3 run.py run` |
| **Hour** | Leave blank |
| **Minute** | `0` |
| **Description** | `FS25 Mod Monitor - Hourly Check` |

**⚠️ IMPORTANT:** Replace `YOUR_USERNAME` with your actual PythonAnywhere username!

**Example:**
```bash
cd /home/johnsmith/FS25-Mod-Monitor && python3 run.py run
```

4. **Click "Create"**

### Verify Task Created
You should see in the task list:
```
FS25 Mod Monitor - Hourly Check
Runs every hour at :00
Last run: Not yet run
Next run: [Next hour]:00
```

### Schedule Options
**Every hour (recommended):**
```
Hour: (blank)
Minute: 0
```
Runs at: 1:00, 2:00, 3:00, etc.

**Every 30 minutes:**
```
Hour: (blank)
Minute: 0,30
```
Runs at: 1:00, 1:30, 2:00, 2:30, etc.

**Every 2 hours:**
```
Hour: */2
Minute: 0
```
Runs at: 12:00, 2:00, 4:00, 6:00, etc.

**Specific time once per day:**
```
Hour: 14
Minute: 30
```
Runs at: 2:30 PM daily

## Step 7: Verify It's Working

### Wait for First Run
**The task will run at the top of the next hour.**
If it's currently 2:37 PM, it will run at 3:00 PM.

### Check Task Log
**After scheduled time:**
1. **Dashboard → Tasks**
2. Click on your task
3. View **log output**

**Expected log:**
```
FS25 Mod Monitor - Starting Check
Time: 2024-12-17 03:00:00 PM

✓ Connected to 144.126.153.89 (using FTP)
  Scanning: FS25_Mod1.zip
  ...
✓ Found 15 mods
✓ No changes detected
✓ Connection closed

Check Complete
```

### Test with Real Change
1. **Upload or remove a mod** via FileZilla/G-Portal
2. **Wait for next scheduled run**
3. **Check Discord** for notification
4. **Check task log** for confirmation

**Expected Discord notification:**
```
🚜 Farming Simulator 25 - Mod Changes Detected

✅ [ADDED] FS25_NewMod.zip
Title: New Mod Name
Version: 1.0.0.0
Author: Mod Creator
Size: 45.23 MB

📊 Current Server Status
Total Mods on Server: 16
Total Size: 1.28 GB

Checked at 2024-12-17 03:00 PM
```

## Updating the Monitor

### When to Update
- New version released
- Bug fixes available
- New features added

### Update Steps
**If you used Git (Option A):**
```bash
# Open Bash console
cd ~/FS25-Mod-Monitor

# Pull latest changes
git pull origin main

# Reinstall dependencies (if updated)
pip3 install --user -r requirements.txt

# Test
python3 run.py test
```

**Your config.py is preserved** (it's gitignored)

**If you uploaded manually (Option B):**
1. Download latest files from GitHub
2. Upload to PythonAnywhere via Files
3. Overwrite old files (EXCEPT config.py!)
4. Test: `python3 run.py test`

## Managing Your Monitor

### View Configuration
```bash
cd ~/FS25-Mod-Monitor
python3 run.py status
```

Shows:
- Server details
- Number of tracked mods
- Config file exists

### View Current State
```bash
cat ~/FS25-Mod-Monitor/mod_state.json
```

Shows all currently tracked mods.

### Reset Baseline
```bash
# Delete state file
rm ~/FS25-Mod-Monitor/mod_state.json

# Next run will create new baseline
```

⚠️ **Warning:** Next run will show all mods as "ADDED"

### Manual Run
```bash
cd ~/FS25-Mod-Monitor
python3 run.py run
```

Runs monitor immediately (doesn't wait for scheduled time).

## Troubleshooting

### Task Not Running
**Check task is enabled:**
1. Dashboard → Tasks
2. Verify task exists
3. Check "Next run" shows a time

**Verify paid account:**
- Free accounts: Only 1 task per day
- Need Hacker plan ($5/month) for hourly

**Check task log for errors:**
1. Click task
2. View log
3. Look for error messages

### "No such file or directory" Error
**Cause:** Wrong path in task command
**Fix:**
```bash
# Get your username
whoami
# Returns: your_username

# Update task command to:
cd /home/your_username/FS25-Mod-Monitor && python3 run.py run
```

### "Module not found" Error
**Cause:** Dependencies not installed
**Fix:**
```bash
cd ~/FS25-Mod-Monitor
pip3 install --user -r requirements.txt

# If that fails, install individually:
pip3 install --user paramiko
pip3 install --user requests
```

### "Read-only file system" Error
**Cause:** Trying to write outside home directory
**Fix:** Ensure task uses `cd /home/USERNAME/FS25-Mod-Monitor`

All files should be in your home directory.

### No Discord Notifications
**Check Discord webhook:**
```bash
python3 run.py test-discord
```

Should send test message to Discord.

**Check task log:**
Look for errors about Discord.

**Verify changes were made:**
Monitor only notifies when changes detected.

### Connection Timeout
**Check PythonAnywhere network:**
- Most servers work fine
- Some servers may be blocked
- Check console for connection errors

**Test manually:**
```bash
python3 run.py test-ftp
```

## Multiple Servers

### Running Multiple Monitors
**Create separate directories:**
```bash
cd ~

# Clone for server 1
git clone https://github.com/mattstub/FS25-Mod-Monitor.git Server1
cd Server1
cp config.example.py config.py
# Edit config.py with Server 1 credentials

# Clone for server 2
cd ~
git clone https://github.com/mattstub/FS25-Mod-Monitor.git Server2
cd Server2
cp config.example.py config.py
# Edit config.py with Server 2 credentials
```

**Create separate tasks:**
**Task 1:**
```
Command: cd /home/USERNAME/Server1 && python3 run.py run
Hour: (blank)
Minute: 0
```
**Task 2:**
```
Command: cd /home/USERNAME/Server2 && python3 run.py run
Hour: (blank)
Minute: 30
```

Offset by 30 minutes to spread load.

## Best Practices

### Security
✅ **Never share your PythonAnywhere password**  
✅ **Keep config.py private** (it's in home directory, secure by default)  
✅ **Use strong FTP password**  
✅ **Don't share Discord webhook URL**  

### Maintenance
✅ **Check task log weekly** - Ensure running without errors  
✅ **Update monthly** - Pull latest fixes and features  
✅ **Test after server changes** - Verify credentials still work  
✅ **Monitor Discord** - Ensure notifications arriving  

### Performance
✅ **Hourly schedule is fine** - Very lightweight  
✅ **Don't over-schedule** - Every 5 minutes is overkill  
✅ **Offset multiple servers** - Spread out scheduled times  

## Cost Breakdown

**PythonAnywhere Hacker Plan:**
- **Cost:** $5/month (billed monthly)
- **Includes:**
  - Unlimited scheduled tasks
  - 1 GB disk space (plenty for monitor)
  - Daily backups
  - SSH/console access
  - Web-based file editor

**Total Cost:** $5/month for 24/7 monitoring

**Alternatives:**
- Raspberry Pi: $35 one-time, free ongoing
- Local PC: Free, but only works when on

## Limits & Quotas

**PythonAnywhere Hacker Plan:**
- ✅ CPU: 100 seconds per day (monitor uses < 5 seconds per run)
- ✅ Network: Allowed to most FTP servers
- ✅ Storage: 1 GB (monitor uses < 10 MB)
- ✅ Tasks: Unlimited
- ✅ Consoles: 2 simultaneous

**More than enough for multiple monitors!**

## Advanced Configuration

### Custom Python Version

**PythonAnywhere default:** Python 3.10 (works great)

**To use different version:**
```bash
# Use specific Python version
python3.11 run.py run
```

### Email Notifications on Errors
**Set up email:**
1. Dashboard → Tasks
2. Edit task
3. Add email to "Email on failure"

Sends email if task returns error.

### Backup Your Configuration
**Download config.py:**
1. Dashboard → Files
2. Navigate to `FS25-Mod-Monitor`
3. Click `config.py`
4. Click **Download**

Store securely (contains passwords).

## Next Steps

- ✅ **Monitor is running** - Check Discord for notifications
- 📊 **View logs** - Verify successful runs
- 🔄 **Make a test change** - Upload/remove mod to test
- 📚 **Learn more** - Check [Using Commands](Using-Commands)

## Quick Reference
```bash
# Navigate to project
cd ~/FS25-Mod-Monitor

# Test everything
python3 run.py test

# Run manually
python3 run.py run

# Update from GitHub
git pull origin main

# View status
python3 run.py status

# Reset baseline
rm mod_state.json
```

## Support

**PythonAnywhere issues:**
- [PythonAnywhere Help](https://help.pythonanywhere.com)
- [PythonAnywhere Forums](https://www.pythonanywhere.com/forums/)

**Monitor issues:**
- [Common Issues](Common-Issues-and-Solutions)
- [FAQ](FAQ)
- [GitHub Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)

**Congratulations!** Your monitor is now running 24/7 in the cloud! 🎉🚜
