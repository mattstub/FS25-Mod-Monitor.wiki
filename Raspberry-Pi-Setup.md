# Raspberry Pi Setup
Complete guide for setting up 24/7 local monitoring with a Raspberry Pi.

## Overview

**Raspberry Pi** is a small, affordable computer perfect for running the monitor 24/7.

**Why Raspberry Pi?**
- ✅ One-time hardware cost ($35-75)
- ✅ 24/7 operation
- ✅ No monthly fees
- ✅ Runs in your home/office
- ✅ Full control over everything
- ✅ Low power consumption (~$5/year electricity)

**Cost:** $35-75 one-time + ~$5/year power

## What You Need

### Hardware
**Required:**
- [ ] Raspberry Pi (any model works, see recommendations below)
- [ ] MicroSD card (8GB minimum, 16GB+ recommended)
- [ ] Power supply (official recommended)
- [ ] Internet connection (WiFi or Ethernet)

**Optional but helpful:**
- Monitor (for initial setup, can go headless after)
- Keyboard + mouse (for initial setup)
- Case (protects the Pi)
- SD card reader (for flashing OS)

### Raspberry Pi Model Recommendations

| Model | Price | RAM | Recommendation |
|-------|-------|-----|----------------|
| **Pi Zero 2 W** | $15 | 512MB | Budget option, slower but works |
| **Pi 3 Model B+** | $35 | 1GB | Good balance, recommended |
| **Pi 4 (2GB)** | $45 | 2GB | More than enough |
| **Pi 4 (4GB)** | $55 | 4GB | Overkill but great |
| **Pi 5 (4GB)** | $60 | 4GB | Latest, fastest (overkill) |

**Recommendation:** Pi 3 B+ or Pi 4 (2GB) - Perfect for this task

### Where to Buy
**Official:**
- [Raspberry Pi Foundation](https://www.raspberrypi.com/products/)
- CanaKit (includes everything needed)
- Adafruit
- Micro Center (if local)

**Kits vs Individual:**
- **Kits:** Include everything (Pi, SD card, power, case) ~$60-90
- **Individual:** Buy components separately if you have some

## Step 1: Prepare Raspberry Pi

### Flash Raspberry Pi OS
**Download Raspberry Pi Imager:**
1. Go to [raspberrypi.com/software](https://www.raspberrypi.com/software/)
2. Download for your computer (Windows/Mac/Linux)
3. Install and run

**Flash the OS:**
1. **Choose OS:**
   - Raspberry Pi OS (64-bit) recommended
   - Or Raspberry Pi OS Lite (no desktop, smaller)

2. **Choose Storage:**
   - Select your SD card

3. **Settings (gear icon):**
   - Set hostname: `fs25monitor`
   - Enable SSH ✅
   - Set username: `pi` (or custom)
   - Set password: (choose strong password)
   - Configure WiFi (if using WiFi)
     - SSID: Your network name
     - Password: Your WiFi password
   - Set timezone

4. **Write:**
   - Click "WRITE"
   - Confirm (will erase SD card)
   - Wait for completion

### Boot the Pi
1. **Insert SD card** into Raspberry Pi
2. **Connect:**
   - Ethernet cable (recommended) OR WiFi (configured above)
   - Power supply
3. **Power on** - Red LED should light up
4. **Wait 1-2 minutes** for first boot

### Connect to Pi
**Option A: SSH (Headless - No Monitor)**
```bash
# From your computer
ssh pi@fs25monitor.local
# Or if .local doesn't work:
ssh pi@[IP_ADDRESS]

# Enter password you set during imaging
```

**Find IP address if needed:**
- Check your router's DHCP client list
- Or use network scanner (Fing app)

**Option B: Direct (Monitor + Keyboard)**
1. Connect monitor via HDMI
2. Connect keyboard + mouse
3. Log in with username/password

## Step 2: Initial Setup

### Update System
```bash
# Update package list
sudo apt update

# Upgrade installed packages
sudo apt upgrade -y

# This may take 5-10 minutes on first run
```

### Install Required Software
```bash
# Install Git and Python tools
sudo apt install git python3 python3-pip -y

# Verify installation
python3 --version
# Should show: Python 3.x.x

git --version
# Should show: git version 2.x.x
```

### Set Static IP (Optional but Recommended)
**Why:** So you can always find your Pi at same IP address
**Edit dhcpcd.conf:**
```bash
sudo nano /etc/dhcpcd.conf
```
**Add at bottom (for Ethernet):**
```
interface eth0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```
**Or for WiFi:**
```
interface wlan0
static ip_address=192.168.1.100/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```
**Adjust values:**
- `192.168.1.100` - Choose unused IP on your network
- `192.168.1.1` - Your router's IP (usually this)
**Save:** Ctrl+O, Enter, Ctrl+X
**Reboot:**
```bash
sudo reboot
```
**Reconnect using new IP:**
```bash
ssh pi@192.168.1.100
```

## Step 3: Install Monitor

### Clone Repository
```bash
# Navigate to home directory
cd ~

# Clone the monitor
git clone https://github.com/mattstub/FS25-Mod-Monitor.git

# Navigate into directory
cd FS25-Mod-Monitor

# Verify files
ls -la
```

### Install Python Dependencies
```bash
# Install dependencies
pip3 install -r requirements.txt

# Verify installation
pip3 list | grep -E "paramiko|requests"
```

Should show:
```
paramiko    3.4.0
requests    2.31.0
```

### Create Configuration
```bash
# Copy template
cp config.example.py config.py

# Edit configuration
nano config.py
```

**Add your credentials:**
```python
# Server Connection
SFTP_HOST = "144.126.153.89"
SFTP_PORT = 21
SFTP_USERNAME = "g123456"
SFTP_PASSWORD = "YourPasswordHere"
SFTP_MODS_PATH = "/mods"

# Discord Webhook
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."

# State File
STATE_FILE = "mod_state.json"
```

**Save:** Ctrl+O, Enter, Ctrl+X

## Step 4: Test the Monitor

### Run Tests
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

### Run Monitor Once
```bash
python3 run.py run
```

**Expected output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89
✓ Found 15 mods
✓ No changes detected (first run)
```

**First run:** Creates baseline, no Discord notification (normal)

## Step 5: Schedule Automatic Monitoring

### Edit Crontab
```bash
crontab -e
```

**First time:** Choose editor (nano is easiest - usually option 1)

### Add Scheduled Task
**At the bottom of the file, add:**
**Every hour at :00:**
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

### Cron Format Explained
```
* * * * * command
│ │ │ │ │
│ │ │ │ └─── Day of week (0-7, Sunday=0 or 7)
│ │ │ └───── Month (1-12)
│ │ └─────── Day of month (1-31)
│ └───────── Hour (0-23)
└─────────── Minute (0-59)
```

**Examples:**
- `0 * * * *` - Every hour at :00
- `*/15 * * * *` - Every 15 minutes
- `30 2 * * *` - Daily at 2:30 AM
- `0 */6 * * *` - Every 6 hours

### Save Crontab
**Nano:**
- Save: Ctrl+O, Enter
- Exit: Ctrl+X
**You should see:**
```
crontab: installing new crontab
```

### Verify Cron Job
```bash
# List your cron jobs
crontab -l

# Should show your scheduled line
```

## Step 6: Enable Logging (Recommended)

### Log to File
**Edit crontab again:**
```bash
crontab -e
```
**Modify your line to include logging:**
```cron
0 * * * * cd /home/pi/FS25-Mod-Monitor && python3 run.py run >> /home/pi/monitor.log 2>&1
```
**This will:**
- Append output to `~/monitor.log`
- Include errors (2>&1)
- Keep history of all runs

### View Logs
```bash
# View last 20 lines
tail -20 ~/monitor.log

# Follow log in real-time
tail -f ~/monitor.log

# Search for errors
grep -i error ~/monitor.log

# View specific date
grep "2024-12-17" ~/monitor.log
```

### Log Rotation (Prevent Large Files)
**Create logrotate config:**
```bash
sudo nano /etc/logrotate.d/fs25-monitor
```
**Add:**
```
/home/pi/monitor.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
}
```
**Save and exit**
This keeps 4 weeks of logs, compressed.

## Step 7: Verify It's Working

### Check Cron Logs
```bash
# View cron execution logs
grep CRON /var/log/syslog | tail -20
```

**Should see:**
```
Dec 17 14:00:01 fs25monitor CRON[1234]: (pi) CMD (cd /home/pi/FS25-Mod-Monitor && python3 run.py run)
```

### Check Monitor Logs
```bash
tail -20 ~/monitor.log
```

**Should see:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89
✓ Found 15 mods
✓ No changes detected
```

### Test with Real Change
1. **Upload or remove a mod** on your server
2. **Wait for next scheduled run**
3. **Check Discord** for notification
4. **Check log** for confirmation

## Updating the Monitor

### Pull Latest Changes
```bash
cd ~/FS25-Mod-Monitor

# Pull updates from GitHub
git pull origin main

# Reinstall dependencies (if updated)
pip3 install -r requirements.txt

# Test
python3 run.py test
```

**Your config.py is preserved** (it's gitignored)

## Managing Your Raspberry Pi

### Remote Access
**SSH from anywhere:**
```bash
ssh pi@your-pi-ip-address
```

**Or set up port forwarding on router for external access**

### Monitoring Pi Health
**Check temperature:**
```bash
vcgencmd measure_temp
```

Should be < 80°C (176°F)

**Check memory:**
```bash
free -h
```

**Check disk space:**
```bash
df -h
```

**Check system load:**
```bash
top
```

Press `q` to quit

### Reboot Schedules (Optional)
**Weekly reboot for stability:**
```bash
crontab -e
```
**Add:**
```cron
0 4 * * 0 sudo reboot
```

Reboots every Sunday at 4:00 AM

### Automatic Updates (Optional)
**Install unattended-upgrades:**
```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

Select "Yes" to enable.

## Troubleshooting

### Cron Job Not Running
**Check cron service:**
```bash
sudo systemctl status cron
```

Should show "active (running)"

**Restart cron if needed:**
```bash
sudo systemctl restart cron
```

### Script Runs Manually But Not Via Cron
**Use absolute paths:**
```cron
# Instead of relative paths, use full paths
0 * * * * cd /home/pi/FS25-Mod-Monitor && /usr/bin/python3 run.py run
```

**Check PATH in cron:**
```cron
# Add at top of crontab
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### No Discord Notifications
**Check logs for errors:**
```bash
tail -50 ~/monitor.log
```

**Test Discord manually:**
```bash
cd ~/FS25-Mod-Monitor
python3 run.py test-discord
```

**Verify Pi has internet:**
```bash
ping -c 4 google.com
```

### Pi Won't Boot
**Common issues:**

**Power supply insufficient:**
- Use official Raspberry Pi power supply
- Minimum 3A for Pi 4, 2.5A for Pi 3

**SD card corrupted:**
- Reflash with Raspberry Pi Imager
- Use quality SD card (SanDisk, Samsung)

**Overheating:**
- Add heatsinks
- Ensure good ventilation
- Consider case with fan

### Can't SSH to Pi
**Check Pi is on:**
- Green LED should flicker (disk activity)

**Check network connection:**
- Ethernet: Link light on port
- WiFi: Check router's connected devices

**Try IP address instead of hostname:**
```bash
ssh pi@192.168.1.100
```

**Verify SSH is enabled:**
- May need to use monitor/keyboard to enable
- Run: `sudo raspi-config`
- Interface Options → SSH → Enable

## Multiple Servers

### Run Multiple Monitors
**Clone for each server:**
```bash
cd ~

# Server 1
git clone https://github.com/mattstub/FS25-Mod-Monitor.git Server1
cd Server1
cp config.example.py config.py
nano config.py  # Configure Server 1

# Server 2
cd ~
git clone https://github.com/mattstub/FS25-Mod-Monitor.git Server2
cd Server2
cp config.example.py config.py
nano config.py  # Configure Server 2
```

**Schedule separately:**
```bash
crontab -e
```

**Add:**
```cron
# Server 1 - Every hour
0 * * * * cd /home/pi/Server1 && python3 run.py run >> /home/pi/server1.log 2>&1

# Server 2 - Every hour (offset by 30 min)
30 * * * * cd /home/pi/Server2 && python3 run.py run >> /home/pi/server2.log 2>&1
```

## Power Management

### Power Consumption
**Typical usage:**
- Pi 3 B+: ~3W
- Pi 4 (2GB): ~6W
- Pi 4 (4GB): ~7W

**Annual cost:**
- ~$5/year at $0.12/kWh

### UPS / Battery Backup (Optional)
**Recommended for clean shutdowns during power outages:**
- PiJuice HAT
- Geekworm UPS
- Standard UPS with USB

Prevents SD card corruption from power loss.

## Security Best Practices

### Change Default Password
```bash
passwd
```

Enter new strong password.

### Update Regularly
```bash
sudo apt update
sudo apt upgrade -y
```

Run monthly.

### Firewall (Optional)
```bash
# Install UFW
sudo apt install ufw -y

# Allow SSH
sudo ufw allow 22/tcp

# Enable firewall
sudo ufw enable
```

### Fail2ban (Optional)
**Protect against SSH brute force:**
```bash
# Install fail2ban
sudo apt install fail2ban -y

# Enable and start
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## Advanced Configuration

### Run on Boot (Alternative to Cron)
**Create systemd service:**
```bash
sudo nano /etc/systemd/system/fs25-monitor.service
```

**Add:**
```ini
[Unit]
Description=FS25 Mod Monitor
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=pi
WorkingDirectory=/home/pi/FS25-Mod-Monitor
ExecStart=/usr/bin/python3 run.py run

[Install]
WantedBy=multi-user.target
```

**Create timer:**
```bash
sudo nano /etc/systemd/system/fs25-monitor.timer
```

**Add:**
```ini
[Unit]
Description=Run FS25 Monitor hourly

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

**Enable:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable fs25-monitor.timer
sudo systemctl start fs25-monitor.timer
```

### Email Notifications on Errors
**Install msmtp:**
```bash
sudo apt install msmtp msmtp-mta -y
```

**Configure (for Gmail):**
```bash
nano ~/.msmtprc
```

**Add:**
```
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt

account        gmail
host           smtp.gmail.com
port           587
from           your-email@gmail.com
user           your-email@gmail.com
password       your-app-password

account default : gmail
```

**Secure file:**
```bash
chmod 600 ~/.msmtprc
```

**Test:**
```bash
echo "Test email" | msmtp your-email@gmail.com
```

## Maintenance Checklist
**Weekly:**
- [ ] Check Discord notifications still arriving
- [ ] Review logs for errors: `tail -50 ~/monitor.log`

**Monthly:**
- [ ] Update system: `sudo apt update && sudo apt upgrade -y`
- [ ] Update monitor: `cd ~/FS25-Mod-Monitor && git pull`
- [ ] Check disk space: `df -h`
- [ ] Check temperature: `vcgencmd measure_temp`

**Quarterly:**
- [ ] Review and clean old logs
- [ ] Verify backup power (if using UPS)
- [ ] Test recovery (simulate power loss)

## Next Steps
- ✅ **Monitor running** - Check Discord for notifications
- 📊 **Review logs** - Verify successful runs
- 🔄 **Test with change** - Upload/remove mod
- 🔒 **Secure your Pi** - Change password, enable firewall
- 📚 **Learn more** - [Using Commands](Using-Commands)

## Quick Reference

```bash
# Navigate to project
cd ~/FS25-Mod-Monitor

# Test everything
python3 run.py test

# Run manually
python3 run.py run

# Update
git pull origin main

# View logs
tail -f ~/monitor.log

# Edit cron schedule
crontab -e

# Check cron runs
grep CRON /var/log/syslog | tail
```

**Your Raspberry Pi is now a dedicated 24/7 monitoring station!** 🎉🚜
