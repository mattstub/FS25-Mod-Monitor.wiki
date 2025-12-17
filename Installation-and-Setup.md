# Installation & Setup
Get the FS25 Mod Monitor up and running in minutes.

## Prerequisites
Before you begin, make sure you have:
- ✅ **Python 3.7 or higher** - [Download Python](https://www.python.org/downloads/)
- ✅ **G-Portal server** (or other FS25 hosting) with FTP access
- ✅ **Discord server** where you can create webhooks
- ✅ **Git** (optional, but recommended) - [Download Git](https://git-scm.com/)

## Step 1: Get the Code
### Option A: Clone with Git (Recommended)
```bash
git clone https://github.com/mattstub/FS25-Mod-Monitor.git
cd FS25-Mod-Monitor
```

### Option B: Download ZIP
1. Go to [GitHub repository](https://github.com/mattstub/FS25-Mod-Monitor)
2. Click **Code** → **Download ZIP**
3. Extract to a folder
4. Open terminal/command prompt in that folder

## Step 2: Run Setup
The setup command will:
- Create your `config.py` file
- Install required Python packages
- Prepare the monitor for use

```bash
python run.py setup
```

**Expected output:**
```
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

## Step 3: Get Your Credentials
You'll need three things:

### A. FTP/SFTP Connection Details
Get these from your **G-Portal control panel**:
1. Log into G-Portal
2. Go to your FS25 server
3. Find **FTP Access** or **SFTP** section
4. Note down:
   - **Server/Host:** (IP address like `144.126.153.89` or hostname)
   - **Port:** (usually `21` for FTP or `22` for SFTP)
   - **Username:** (your FTP username)
   - **Password:** (your FTP password)
   - **Mods Path:** (where mods are stored, usually `/mods`)
> 💡 **Tip:** Most G-Portal servers use **FTP on port 21**, not SFTP

### B. Discord Webhook URL
1. Open Discord
2. Right-click the channel where you want notifications → **Edit Channel**
3. Go to **Integrations** → **Webhooks** → **New Webhook**
4. Click **Copy Webhook URL**
5. Save this URL - you'll need it next

**Example webhook URL:**
```
https://discord.com/api/webhooks/1234567890/AbCdEfGhIjKlMnOpQrStUvWxYz-1234567890
```

> ⚠️ **Keep this URL secret!** Anyone with it can post to your channel.

## Step 4: Configure the Monitor
Edit `config.py` with your credentials:

### On Windows:
```cmd
notepad config.py
```

### On Mac/Linux:
```bash
nano config.py
```

### On VS Code:
```bash
code config.py
```

### What to Fill In:
```python
# Server Connection Settings
SFTP_HOST = "144.126.153.89"          # Your G-Portal server IP
SFTP_PORT = 21                        # 21 for FTP, 22 for SFTP
SFTP_USERNAME = "g123456"             # Your FTP username
SFTP_PASSWORD = "YourPasswordHere"    # Your FTP password
SFTP_MODS_PATH = "/mods"              # Path to mods folder

# Discord Webhook
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL_HERE"

# Monitoring Settings (optional)
STATE_FILE = "mod_state.json"              # Leave as default
```

**Save the file** when done.

## Step 5: Test Your Setup
Test everything works before deploying:

```bash
python run.py test
```

This runs all tests automatically:
1. ✅ FTP connection test
2. ✅ Discord webhook test

### Expected Output:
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

### If Tests Fail:
See [Testing Your Setup](Testing-Your-Setup) for detailed troubleshooting.

## Step 6: First Run
Run the monitor once to establish a baseline:

```bash
python run.py run
```

**First run output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89 (using FTP)
  Scanning: FS25_JohnDeere.zip
  Scanning: FS25_Map.zip
  ...
✓ Found 15 mods
✓ No changes detected (first run creates baseline)
✓ Connection closed

Check Complete
```

> 💡 **Note:** First run won't send Discord notifications - it's just creating a baseline. Future runs will detect changes!

## Step 7: Schedule Automatic Checks
Now that it works, set it up to run automatically:

### Choose Your Platform:
- **[PythonAnywhere](PythonAnywhere-Setup)** - Cloud hosting ($5/month for hourly checks)
- **[Raspberry Pi](Raspberry-Pi-Setup)** - 24/7 local monitoring (one-time hardware cost)
- **[Local Machine](Local-Machine-Setup)** - Run on your PC when it's on (free)

## Verification Checklist
Before moving on, verify:
- [ ] `config.py` exists and has your credentials
- [ ] `python run.py test` shows all tests passing
- [ ] `python run.py run` completes without errors
- [ ] You see "Found X mods" in the output
- [ ] You have a `mod_state.json` file created

## Next Steps
✅ **Installation complete!** Choose what to do next:
- 📘 **Learn the commands:** [Using Commands](Using-Commands)
- 🔧 **Deploy automatically:** Choose from [Deployment Options](#step-7-schedule-automatic-checks)
- 🧪 **Test individual components:** [Testing Your Setup](Testing-Your-Setup)
- ⚙️ **Customize settings:** [Configuration Options](Configuration-Options)

## Quick Troubleshooting

### "config.py not found"
Run `python run.py setup` first.

### "Connection failed"
- Verify SFTP_HOST, SFTP_PORT, username, and password
- Check if server is online
- See [Testing Your Setup](Testing-Your-Setup)

### "Discord webhook failed"
- Verify webhook URL is complete and correct
- Check webhook still exists in Discord
- See [Testing Your Setup](Testing-Your-Setup)

### "No module named..."
Run `python run.py install` to install dependencies.

**Need more help?** See [Common Issues & Solutions](Common-Issues-and-Solutions)
