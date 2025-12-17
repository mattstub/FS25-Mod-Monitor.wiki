# Local Machine Setup
Guide for running the monitor on your personal computer (Windows, Mac, or Linux).

## Overview

**Local Machine** means running the monitor on your everyday computer.

**Pros:**
- ✅ Free (no additional cost)
- ✅ Easy to set up
- ✅ Easy to test and troubleshoot
- ✅ Full control

**Cons:**
- ❌ Only works when computer is on
- ❌ Not true 24/7 monitoring
- ❌ Must leave computer running

**Best for:**
- Testing the monitor
- Occasional checking
- When you already leave computer on 24/7
- Development and debugging

## Prerequisites
- [ ] Python 3.7 or higher
- [ ] Git (optional but recommended)
- [ ] Computer that's on when you want to check
- [ ] Admin/sudo access (for scheduling)

## Installation

### Step 1: Install Python
**Windows:**
1. Download from [python.org](https://www.python.org/downloads/)
2. Run installer
3. ✅ **Check "Add Python to PATH"** (important!)
4. Click "Install Now"
5. Verify:
   ```cmd
   python --version
   ```

**Mac:**
```bash
# Using Homebrew (recommended)
brew install python3

# Verify
python3 --version
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip -y

# Fedora
sudo dnf install python3 python3-pip -y

# Verify
python3 --version
```

### Step 2: Download Monitor
**Option A: Clone with Git (Recommended)**
```bash
# Navigate to where you want the project
cd ~/Documents  # Mac/Linux
cd C:\Users\YourName\Documents  # Windows

# Clone repository
git clone https://github.com/mattstub/FS25-Mod-Monitor.git

# Navigate into directory
cd FS25-Mod-Monitor
```

**Option B: Download ZIP**
1. Go to [GitHub repository](https://github.com/mattstub/FS25-Mod-Monitor)
2. Click **Code** → **Download ZIP**
3. Extract to a folder (e.g., `Documents/FS25-Mod-Monitor`)
4. Open terminal/command prompt in that folder

### Step 3: Install Dependencies
**Windows:**
```cmd
pip install -r requirements.txt
```

**Mac/Linux:**
```bash
pip3 install -r requirements.txt

# Or if that fails:
python3 -m pip install -r requirements.txt
```

**Verify:**
```bash
pip list | grep -E "paramiko|requests"  # Mac/Linux
pip list | findstr "paramiko requests"  # Windows
```

Should show:
```
paramiko    3.4.0
requests    2.31.0
```

### Step 4: Configure
```bash
# Copy template
cp config.example.py config.py  # Mac/Linux
copy config.example.py config.py  # Windows

# Edit with your preferred editor
nano config.py           # Terminal editor
notepad config.py        # Windows
code config.py           # VS Code
```

**Add your credentials:**
```python
SFTP_HOST = "144.126.153.89"
SFTP_PORT = 21
SFTP_USERNAME = "g123456"
SFTP_PASSWORD = "YourPasswordHere"
SFTP_MODS_PATH = "/mods"

DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."

STATE_FILE = "mod_state.json"
```

### Step 5: Test
```bash
# Windows
python run.py test

# Mac/Linux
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

## Running the Monitor

### Manual Run
**Windows:**
```cmd
python run.py run
```

**Mac/Linux:**
```bash
python3 run.py run
```

**Expected output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89
✓ Found 15 mods
✓ No changes detected
```

### Running Regularly (Manual)
**You need to remember to run:**
```bash
# Check for changes
python run.py run

# If mods changed, you'll get Discord notification
```

**This is NOT automatic** - you must run manually.

For automatic, see [Scheduling](#scheduling-automatic-checks) below.

## Scheduling Automatic Checks

### Windows - Task Scheduler
**Step 1: Open Task Scheduler**
1. Press `Win + R`
2. Type `taskschd.msc`
3. Press Enter

**Step 2: Create Basic Task**
1. Click **Action** → **Create Basic Task**
2. **Name:** `FS25 Mod Monitor`
3. **Description:** `Check for mod changes hourly`
4. Click **Next**

**Step 3: Trigger**
1. Select **Daily**
2. Click **Next**
3. Start: **Today**
4. Recur every: **1 day**
5. Click **Next**

**Step 4: Action**
1. Select **Start a program**
2. Click **Next**
3. **Program/script:** 
   ```
   python.exe
   ```
   Or full path:
   ```
   C:\Users\YourName\AppData\Local\Programs\Python\Python311\python.exe
   ```
4. **Add arguments:**
   ```
   run.py run
   ```
5. **Start in:**
   ```
   C:\Users\YourName\Documents\FS25-Mod-Monitor
   ```
   (Use your actual path!)
6. Click **Next** → **Finish**

**Step 5: Configure for Hourly**
1. **Find your task** in Task Scheduler Library
2. **Right-click** → **Properties**
3. **Triggers tab** → Select your trigger → **Edit**
4. Check **"Repeat task every:"** → **1 hour**
5. **For a duration of:** → **Indefinitely**
6. Click **OK**

**Step 6: Additional Settings**
**In Properties:**
**General tab:**
- ☐ Run only when user is logged on (if you're always logged in)
- ☑ Run whether user is logged on or not (to run when locked)
- ☑ Run with highest privileges (if needed)
**Conditions tab:**
- ☐ Start task only if computer is on AC power (uncheck for laptops)
- ☐ Stop if computer switches to battery power (uncheck)
**Settings tab:**
- ☑ Allow task to be run on demand
- ☑ Run task as soon as possible after scheduled start is missed
**Click OK**, enter your password if prompted.

**Step 7: Test Task**
1. **Right-click your task** → **Run**
2. Check Discord for notification (if mods changed)
3. Check **History** tab to see if it ran

### Mac - launchd
**Step 1: Create Launch Agent**
```bash
mkdir -p ~/Library/LaunchAgents

nano ~/Library/LaunchAgents/com.fs25monitor.plist
```

**Step 2: Add Configuration**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.fs25monitor</string>
    
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/python3</string>
        <string>/Users/YOUR_USERNAME/Documents/FS25-Mod-Monitor/run.py</string>
        <string>run</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/Users/YOUR_USERNAME/Documents/FS25-Mod-Monitor</string>
    
    <key>StartInterval</key>
    <integer>3600</integer>
    
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/fs25monitor.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/fs25monitor_error.log</string>
    
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

**Replace `YOUR_USERNAME` with your actual username!**

**Find python3 path:**
```bash
which python3
# Use this path in ProgramArguments
```

**Save:** Ctrl+O, Enter, Ctrl+X

**Step 3: Load Launch Agent**
```bash
# Load the agent
launchctl load ~/Library/LaunchAgents/com.fs25monitor.plist

# Verify it's loaded
launchctl list | grep fs25monitor
```

**Step 4: Test**
```bash
# Manually trigger
launchctl start com.fs25monitor

# Check logs
tail -f ~/fs25monitor.log
```

**Schedule Intervals:**

**Every hour (3600 seconds):**
```xml
<key>StartInterval</key>
<integer>3600</integer>
```

**Every 30 minutes (1800 seconds):**
```xml
<key>StartInterval</key>
<integer>1800</integer>
```

**Every 2 hours (7200 seconds):**
```xml
<key>StartInterval</key>
<integer>7200</integer>
```

### Linux - Cron
**Step 1: Edit Crontab**
```bash
crontab -e
```

First time: Choose editor (nano is easiest - usually option 1)

**Step 2: Add Schedule**

**Every hour:**
```cron
0 * * * * cd /home/username/FS25-Mod-Monitor && python3 run.py run
```

**Every 30 minutes:**
```cron
*/30 * * * * cd /home/username/FS25-Mod-Monitor && python3 run.py run
```

**Every 2 hours:**
```cron
0 */2 * * * cd /home/username/FS25-Mod-Monitor && python3 run.py run
```

**With logging:**
```cron
0 * * * * cd /home/username/FS25-Mod-Monitor && python3 run.py run >> ~/monitor.log 2>&1
```

**Replace `/home/username/` with your actual home directory!**

**Save:** Ctrl+O, Enter, Ctrl+X

**Step 3: Verify**
```bash
# List cron jobs
crontab -l

# Check cron service
systemctl status cron

# View logs (after it runs)
tail -f ~/monitor.log
```

## Hiding the Console Window (Windows)

### Method 1: Use pythonw.exe
In Task Scheduler:
- **Program/script:** `pythonw.exe` (instead of `python.exe`)
- **Arguments:** `run.py run`

No console window will appear.

### Method 2: VBS Script
**Create `run_hidden.vbs`:**
```vbs
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "python C:\Path\To\FS25-Mod-Monitor\run.py run", 0, True
```

**Schedule this .vbs file** instead of python directly.

## Updating the Monitor

### With Git
```bash
cd /path/to/FS25-Mod-Monitor

# Pull latest
git pull origin main

# Update dependencies
pip install -r requirements.txt  # Windows
pip3 install -r requirements.txt  # Mac/Linux

# Test
python run.py test  # Windows
python3 run.py test  # Mac/Linux
```

**Your config.py is preserved** (it's gitignored)

### Without Git
1. Download latest ZIP from GitHub
2. Extract to temporary folder
3. Copy these files to your FS25-Mod-Monitor folder:
   - `fs25_mod_monitor.py`
   - `run.py`
   - `requirements.txt`
   - All other .py files
4. **DON'T overwrite `config.py`!**
5. Update dependencies: `pip install -r requirements.txt`
6. Test: `python run.py test`

## Troubleshooting

### "python: command not found"
**Windows:**
- Reinstall Python with "Add to PATH" checked
- Or use full path: `C:\...\python.exe`

**Mac:**
- Use `python3` instead of `python`
- Install via Homebrew

**Linux:**
- Install: `sudo apt install python3`

### Task Scheduler task not running
**Check task history:**
1. Task Scheduler → Your task
2. History tab
3. Look for errors

**Common issues:**
- Wrong path to python.exe
- Wrong "Start in" directory
- Account doesn't have permissions

**Test manually first:**
1. Open CMD
2. Navigate: `cd C:\path\to\FS25-Mod-Monitor`
3. Run: `python run.py run`
4. If this works, check Task Scheduler paths

### Mac launch agent not running
**Check if loaded:**
```bash
launchctl list | grep fs25monitor
```

**Unload and reload:**
```bash
launchctl unload ~/Library/LaunchAgents/com.fs25monitor.plist
launchctl load ~/Library/LaunchAgents/com.fs25monitor.plist
```

**Check logs:**
```bash
tail -50 ~/fs25monitor.log
tail -50 ~/fs25monitor_error.log
```

### Linux cron not running
**Check cron service:**
```bash
sudo systemctl status cron
```

**Check cron ran:**
```bash
grep CRON /var/log/syslog | tail -20
```

**Use absolute paths:**
```cron
0 * * * * cd /home/username/FS25-Mod-Monitor && /usr/bin/python3 run.py run
```

### Computer sleeps and stops monitoring
**Windows:**
1. Settings → Power & Sleep
2. Set "When plugged in, PC goes to sleep after" → **Never**
3. Or schedule wake: Task Scheduler → Conditions → Wake computer

**Mac:**
1. System Settings → Energy Saver
2. "Prevent computer from sleeping automatically" → Check
3. Or use `caffeinate` command

**Linux:**
```bash
# Disable sleep
sudo systemctl mask sleep.target suspend.target hibernate.target
```

## Multiple Servers

**Option 1: Separate directories**
```bash
# Create copies
FS25-Mod-Monitor-Server1/
  ├── config.py (Server 1)
  └── mod_state.json

FS25-Mod-Monitor-Server2/
  ├── config.py (Server 2)
  └── mod_state.json

# Schedule separately
# Task 1: Run from Server1 directory
# Task 2: Run from Server2 directory (offset time)
```

**Option 2: Script wrapper**
**Create `run_all.bat` (Windows):**
```batch
@echo off
cd C:\...\FS25-Mod-Monitor-Server1
python run.py run

cd C:\...\FS25-Mod-Monitor-Server2
python run.py run
```

**Or `run_all.sh` (Mac/Linux):**
```bash
#!/bin/bash
cd ~/FS25-Mod-Monitor-Server1
python3 run.py run

cd ~/FS25-Mod-Monitor-Server2
python3 run.py run
```

**Schedule this single script**

## Best Practices

### When to Use Local Machine
**✅ Good for:**
- Testing and development
- Learning how the monitor works
- Occasional manual checking
- When computer is always on anyway
**❌ Not good for:**
- True 24/7 monitoring
- When you turn off computer at night
- Laptops that move around
- Critical monitoring needs

### Power Management
**If running 24/7 on local machine:**

**Windows:**
- Disable sleep
- Enable "Wake timers" in power settings
- Consider scheduled wake for task

**Mac:**
- Disable sleep
- Use power adapter
- Consider "Energy Saver" schedule

**Linux:**
- Disable sleep/suspend
- Use `systemd` instead of cron (survives sleep)

### Maintenance
**Weekly:**
- Check Discord notifications
- Verify scheduled task still running

**Monthly:**
- Update monitor: `git pull`
- Update Python packages
- Review logs (if logging enabled)

## Comparison: Local vs Cloud vs Pi

| Feature | Local PC | PythonAnywhere | Raspberry Pi |
|---------|----------|----------------|--------------|
| **Cost** | Free | $5/month | $35-75 one-time |
| **24/7** | Only when PC on | Yes | Yes |
| **Setup** | Easy | Easy | Moderate |
| **Power** | High (50-200W) | N/A | Low (3-7W) |
| **Maintenance** | Manual | Automatic | Manual |
| **Best for** | Testing | Easy 24/7 | DIY 24/7 |

## Migration Path

### Start Local → Move to 24/7
**Recommended progression:**
1. **Start Local** (learn how it works)
   - Install and configure
   - Test thoroughly
   - Run manually for a week
2. **Add Scheduling** (semi-automatic)
   - Set up Task Scheduler/cron
   - Run when computer is on
   - Verify it works
3. **Migrate to 24/7** (when ready)
   - Choose: PythonAnywhere ($5/month) or Raspberry Pi ($35)
   - Copy config.py
   - Set up on new platform
   - Keep local install for testing

## Next Steps
- ✅ **Monitor installed** - Run manually to test
- 📅 **Schedule if desired** - Set up automatic checking
- 🔄 **Test with changes** - Upload/remove mod to verify
- 📚 **Learn more** - [Using Commands](Using-Commands)
- 🚀 **Go 24/7** - [PythonAnywhere](PythonAnywhere-Setup) or [Raspberry Pi](Raspberry-Pi-Setup)

## Quick Reference

**Windows:**
```cmd
cd C:\Users\YourName\Documents\FS25-Mod-Monitor
python run.py test        # Test everything
python run.py run         # Run monitor
git pull origin main      # Update
```

**Mac/Linux:**
```bash
cd ~/Documents/FS25-Mod-Monitor
python3 run.py test       # Test everything
python3 run.py run        # Run monitor
git pull origin main      # Update
```

**Your local machine is now monitoring your server!** 🎉🚜

(Consider upgrading to [PythonAnywhere](PythonAnywhere-Setup) or [Raspberry Pi](Raspberry-Pi-Setup) for true 24/7 monitoring)
