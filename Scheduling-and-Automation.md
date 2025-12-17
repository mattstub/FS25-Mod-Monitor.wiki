# Scheduling & Automation
Set up automatic monitoring so you don't have to run the monitor manually.

## Overview

**Manual monitoring:**
```bash
python run.py run
```
You have to remember to run this every time you want to check for changes.

**Automatic monitoring:**
- Runs on a schedule (hourly, every 30 minutes, etc.)
- Detects changes automatically
- Notifies Discord when changes occur
- No manual intervention required

## Deployment Options

Choose the option that best fits your needs:
| Option | Cost | Pros | Cons |
|--------|------|------|------|
| **PythonAnywhere** | $5/month | Easy setup, 24/7 cloud, no hardware | Requires paid account for hourly |
| **Raspberry Pi** | $35 one-time | 24/7 local, one-time cost, full control | Requires hardware, setup |
| **Local Machine** | Free | No extra cost, easy to test | Only works when computer is on |
| **VPS/Cloud Server** | $5-20/month | Full control, always on | More complex setup |

## PythonAnywhere (Recommended for 24/7)

**Best for:** Easy 24/7 cloud monitoring without managing hardware
### Prerequisites
- PythonAnywhere account (paid tier for hourly tasks)
- GitHub account (for easy updates)

### Step 1: Create PythonAnywhere Account
1. Go to [pythonanywhere.com](https://www.pythonanywhere.com)
2. Sign up for account
3. **Upgrade to Hacker plan** ($5/month)
   - Free tier: Only 1 task per day
   - Hacker tier: Unlimited hourly tasks

### Step 2: Upload Project
**Option A: Clone from GitHub (recommended)**
```bash
# Open Bash console on PythonAnywhere
# (Dashboard → Consoles → Bash)

# Clone repository
cd ~
git clone https://github.com/mattstub/FS25-Mod-Monitor.git
cd FS25-Mod-Monitor

# Install dependencies
pip3 install --user -r requirements.txt
```

**Option B: Upload files manually**
1. Dashboard → Files
2. Upload all project files
3. Create directory: `FS25-Mod-Monitor`
4. Upload into that directory

### Step 3: Configure
```bash
# Create config from template
cp config.example.py config.py

# Edit config (use web-based editor)
# Dashboard → Files → FS25-Mod-Monitor → config.py
# Or use nano in bash console:
nano config.py

# Add your credentials
# Save: Ctrl+O, Enter
# Exit: Ctrl+X
```

### Step 4: Test
```bash
# In Bash console
cd ~/FS25-Mod-Monitor

# Test everything
python3 run.py test

# Run once manually
python3 run.py run
```

**Expected:**
- ✅ FTP connection successful
- ✅ Discord webhook successful
- ✅ Monitor runs without errors

### Step 5: Schedule Task
1. **Dashboard → Tasks**
2. **Create a new scheduled task**
3. **Configure:**

| Setting | Value |
|---------|-------|
| **Command** | `cd /home/YOUR_USERNAME/FS25-Mod-Monitor && python3 run.py run` |
| **Hour** | Leave blank (runs every hour) |
| **Minute** | `0` |
| **Description** | `FS25 Mod Monitor - Hourly Check` |

**Replace `YOUR_USERNAME` with your actual PythonAnywhere username!**

4. **Click "Create"**

### Step 6: Verify
**Wait for top of the hour**, then:
1. **Tasks tab** → View your task
2. **Check log** (click task to see output)
3. **Check Discord** for notifications (if mods changed)

**Expected log output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to [server]
✓ Found X mods
✓ No changes detected (or ✓ Detected Y change(s))
```

### Scheduling Options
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
Runs at: 12:00, 2:00, 4:00, etc.

**Specific time daily:**
```
Hour: 14
Minute: 30
```
Runs at: 2:30 PM daily

### Updating on PythonAnywhere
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

**Your config.py is preserved** (it's gitignored).

### PythonAnywhere Troubleshooting
**Task not running:**
- Verify you're on paid tier (Hacker+)
- Check task is enabled
- View task log for errors

**"Read-only file system" error:**
- Ensure running from `/home/YOUR_USERNAME/`
- Don't try to write outside home directory

**"Module not found":**
```bash
# Reinstall dependencies with --user flag
pip3 install --user -r requirements.txt
```

**Connection timeout:**
- PythonAnywhere has network restrictions
- Most FTP servers work fine
- Check allowed domains in network settings

## Raspberry Pi (Recommended for Local 24/7)
**Best for:** Always-on local monitoring, one-time hardware cost, full control

### Prerequisites
- Raspberry Pi (any model, Pi 4 recommended)
- MicroSD card (8GB+)
- Power supply
- Internet connection (WiFi or Ethernet)

### Step 1: Set Up Raspberry Pi
**Install Raspberry Pi OS:**
1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Flash Raspberry Pi OS Lite (or Desktop)
3. Insert SD card and boot Pi

**Initial setup:**
```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Install Git and Python (usually pre-installed)
sudo apt install git python3 python3-pip -y
```

### Step 2: Install Monitor
```bash
# Clone repository
cd ~
git clone https://github.com/mattstub/FS25-Mod-Monitor.git
cd FS25-Mod-Monitor

# Install dependencies
pip3 install -r requirements.txt

# Configure
cp config.example.py config.py
nano config.py
# Add your credentials
```

### Step 3: Test
```bash
# Test everything
python3 run.py test

# Run once
python3 run.py run
```

### Step 4: Schedule with Cron
**Edit crontab:**
```bash
crontab -e

# Choose editor (nano is easiest)
```

**Add scheduling line:**
**Every hour:**
```cron
0 * * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run
```
**Every 30 minutes:**
```cron
*/30 * * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run
```
**Every 2 hours:**
```cron
0 */2 * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run
```
**Daily at 2:00 PM:**
```cron
0 14 * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run
```
**Save and exit:**
- Nano: Ctrl+O, Enter, Ctrl+X

### Step 5: Verify Cron
**Check cron is running:**
```bash
# List your cron jobs
crontab -l

# Check cron service
sudo systemctl status cron
```

**Wait for scheduled time**, then check:

```bash
# View cron logs
grep CRON /var/log/syslog | tail -20

# Check Discord for notifications
```

### Logging Output (Optional)
**Log to file:**
```cron
# With logging
0 * * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run >> ~/monitor.log 2>&1
```

**View logs:**
```bash
tail -f ~/monitor.log
```

### Updating on Raspberry Pi
```bash
cd ~/FS25-Mod-Monitor
git pull origin main
pip3 install -r requirements.txt
python3 run.py test
```

### Raspberry Pi Troubleshooting
**Cron not running:**
```bash
# Check cron service
sudo systemctl status cron

# Restart if needed
sudo systemctl restart cron

# Check logs
grep CRON /var/log/syslog
```

**Script runs manually but not via cron:**
```bash
# Use absolute paths in crontab
0 * * * * cd /home/pi/FS25-Mod-Monitor && /usr/bin/python3 run.py run

# Or specify full path to python
0 * * * * cd /home/pi/FS25-Mod-Monitor && /home/pi/.local/bin/python3 run.py run
```

**No Discord notifications:**
- Check script output in log file
- Ensure Pi has internet connection
- Test manually: `python3 run.py run`

## Local Machine (Windows/Mac/Linux)

**Best for:** Testing, occasional monitoring, when computer is already on

> ⚠️ **Note:** Only works when computer is on. Not suitable for 24/7 monitoring.

### Windows Task Scheduler
**Step 1: Create Basic Task**
1. **Open Task Scheduler:**
   - Press Win+R
   - Type `taskschd.msc`
   - Press Enter
2. **Create Task:**
   - Action → Create Basic Task
   - Name: `FS25 Mod Monitor`
   - Description: `Check for mod changes hourly`
3. **Trigger:**
   - When: Daily
   - Start: Today
   - Recur every: 1 day
4. **Action:**
   - Action: Start a program
   - Program: `python.exe` (or `pythonw.exe` to hide window)
   - Arguments: `C:\path\to\FS25-Mod-Monitor\run.py run`
   - Start in: `C:\path\to\FS25-Mod-Monitor`
5. **Advanced trigger settings:**
   - Check "Repeat task every: 1 hour"
   - For a duration of: Indefinitely

**Step 2: Test Task**
1. Right-click task
2. Click "Run"
3. Check Discord for notification

**Step 3: Configure**
**Run whether user is logged in or not:**
1. Right-click task → Properties
2. General tab → "Run whether user is logged on or not"
3. Enter your password

**Hide console window:**
- Change program to `pythonw.exe` instead of `python.exe`
- Or use VBS script:

**Create `run_hidden.vbs`:**
```vbs
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "python C:\path\to\FS25-Mod-Monitor\run.py run", 0, True
```

Then schedule `run_hidden.vbs` instead.

### Mac (launchd)
**Step 1: Create Launch Agent**
```bash
# Create launch agent file
nano ~/Library/LaunchAgents/com.fs25monitor.plist
```

**Add configuration:**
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
        <string>/Users/YOUR_USERNAME/FS25-Mod-Monitor/run.py</string>
        <string>run</string>
    </array>
    
    <key>WorkingDirectory</key>
    <string>/Users/YOUR_USERNAME/FS25-Mod-Monitor</string>
    
    <key>StartInterval</key>
    <integer>3600</integer>
    
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/monitor.log</string>
    
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/monitor_error.log</string>
</dict>
</plist>
```

**Replace `YOUR_USERNAME` with your actual username!**

**Step 2: Load Launch Agent**
```bash
# Load the agent
launchctl load ~/Library/LaunchAgents/com.fs25monitor.plist

# Check if loaded
launchctl list | grep fs25monitor
```

**Step 3: Test**
```bash
# Trigger manually
launchctl start com.fs25monitor

# Check logs
tail -f ~/monitor.log
```

**Scheduling intervals:**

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

### Linux (systemd timer)
**Step 1: Create Service File**
```bash
sudo nano /etc/systemd/system/fs25-monitor.service
```

**Add:**
```ini
[Unit]
Description=FS25 Mod Monitor
After=network.target

[Service]
Type=oneshot
User=YOUR_USERNAME
WorkingDirectory=/home/YOUR_USERNAME/FS25-Mod-Monitor
ExecStart=/usr/bin/python3 run.py run

[Install]
WantedBy=multi-user.target
```

**Step 2: Create Timer File**
```bash
sudo nano /etc/systemd/system/fs25-monitor.timer
```

**Add:**
```ini
[Unit]
Description=Run FS25 Mod Monitor hourly

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

**Step 3: Enable and Start**
```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable timer
sudo systemctl enable fs25-monitor.timer

# Start timer
sudo systemctl start fs25-monitor.timer

# Check status
sudo systemctl status fs25-monitor.timer
```

**Step 4: Test**
```bash
# Run manually
sudo systemctl start fs25-monitor.service

# Check logs
sudo journalctl -u fs25-monitor.service -f
```

## Choosing Schedule Frequency

### Recommended Frequencies
**Hourly (recommended for most):**
- Good balance of responsiveness and server load
- Detects changes within 1 hour
- Minimal impact on server/bandwidth
**Every 30 minutes:**
- More responsive
- Good if mods change frequently
- Slightly more server load
**Every 2-3 hours:**
- Less frequent checks
- Good if mods rarely change
- Minimal resource usage
**Daily:**
- Only if mods change very rarely
- Not recommended for active servers

### Factors to Consider
**How often do mods change?**
- Frequently (multiple times per day) → Every 30 minutes
- Occasionally (few times per week) → Hourly
- Rarely (once a week or less) → Every 2-3 hours
**Server load concerns:**
- Monitor is very lightweight
- Only downloads modDesc.xml (tiny files)
- Even hourly is negligible impact
**Notification preferences:**
- Want immediate notice → Every 30 minutes
- Can wait a bit → Hourly
- Just want daily summary → Daily

## Monitoring Multiple Servers

**Option 1: Multiple scheduled tasks**
**PythonAnywhere:**
- Create separate directories for each server
- Schedule separate tasks
- Each with own config.py
**Example:**
```
/home/username/FS25-Server1/config.py (Server 1 credentials)
/home/username/FS25-Server2/config.py (Server 2 credentials)

Task 1: cd ~/FS25-Server1 && python3 run.py run
Task 2: cd ~/FS25-Server2 && python3 run.py run
```

**Cron:**
```cron
# Server 1 - hourly
0 * * * * cd /home/pi/FS25-Server1 && python3 run.py run

# Server 2 - hourly (offset by 30 min)
30 * * * * cd /home/pi/FS25-Server2 && python3 run.py run
```

**Option 2: Script wrapper**
**Create `run_all.sh`:**
```bash
#!/bin/bash

# Server 1
cd ~/FS25-Server1
python3 run.py run

# Server 2
cd ~/FS25-Server2
python3 run.py run

# Server 3
cd ~/FS25-Server3
python3 run.py run
```

**Schedule single task:**
```cron
0 * * * * /home/pi/run_all.sh
```

## Troubleshooting Automation

### Script runs manually but not via scheduler
**Check paths:**
- Use absolute paths, not relative
- Verify working directory is correct
**Check permissions:**
```bash
# Make script executable (if needed)
chmod +x run.py

# Check file ownership
ls -la
```
**Check environment:**
- Schedulers may have different PATH
- Specify full path to python
- Set environment variables explicitly

### No Discord notifications when scheduled
**Check logs:**
- View scheduler logs
- Look for errors
- Verify script actually ran
**Test manually:**
```bash
# Run exact command from scheduler
cd /path/to/FS25-Mod-Monitor && python3 run.py run
```
**Common issues:**
- Wrong working directory
- Can't find config.py
- Network not available yet (on boot)

### Task runs but shows errors
**View output:**
- Enable logging to file
- Check error messages
- Run manually to diagnose
**Common errors:**
- Module not found → Install dependencies
- Config not found → Check path
- Permission denied → Check permissions

## Best Practices

### Scheduling
✅ **Start conservative** - Begin with hourly, adjust if needed  
✅ **Offset multiple servers** - Don't run all at same time  
✅ **Log output** - Helps troubleshooting  
✅ **Test first** - Run manually before scheduling  
✅ **Monitor logs** - Check occasionally for errors  

❌ **Don't over-schedule** - Every 5 minutes is overkill  
❌ **Don't ignore errors** - Check logs if notifications stop  
❌ **Don't forget to test** - Verify before deploying  

### Maintenance
**Weekly:**
- Check Discord notifications still working
- Review logs for errors
**Monthly:**
- Update monitor to latest version
- Verify credentials still valid
- Check scheduled task still enabled
**After server changes:**
- Test monitor manually
- Verify credentials
- Check SFTP_MODS_PATH still correct

## Next Steps

- **Configure your schedule:** Choose deployment option above
- **Test automation:** Verify scheduled runs work
- **Monitor results:** Check Discord notifications
- **Optimize schedule:** Adjust frequency as needed
- **Maintain system:** Regular checks and updates

**Need help with scheduling?** See [Common Issues & Solutions](Common-Issues-and-Solutions) or [FAQ](FAQ)
