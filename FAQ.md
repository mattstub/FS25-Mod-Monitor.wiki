# FAQ - Frequently Asked Questions
Quick answers to common questions about the FS25 Mod Monitor.

## General Questions

### What is the FS25 Mod Monitor?
A tool that automatically tracks changes to your Farming Simulator 25 server's mods folder and sends notifications to Discord when mods are added, removed, or updated.

### How much does it cost?
**The monitor itself is completely free and open source.**
**Costs you might have:**
- **$0** - Run locally on your computer (when it's on)
- **$5/month** - PythonAnywhere for 24/7 cloud monitoring
- **~$35 one-time** - Raspberry Pi for 24/7 local monitoring

### Does it work with my hosting provider?

**Yes, if your provider offers:**
- ✅ FTP or SFTP access to the mods folder
- ✅ Ability to list and read files

**Known to work with:**
- G-Portal ✅
- Nitrado ✅
- Self-hosted servers ✅
- Most dedicated servers ✅

**Does NOT work with:**
- ❌ Providers that don't give FTP/SFTP access
- ❌ Peer-to-peer hosting without server access


### Will it slow down my server?
**No!** The monitor:
- Connects via FTP/SFTP (not game protocol)
- Only reads file list and metadata
- Doesn't download entire mod files
- Runs on a schedule (not constantly)
- Has zero impact on game server performance

### Can my friends use it too?
**Yes!** The Discord notifications are visible to everyone in the channel. Everyone on your Discord server will see mod changes.

**For running the monitor:**
- Only one person needs to set it up
- That person needs the FTP credentials
- Everyone benefits from notifications

**Want multiple people to run it?**
- Share the config.py (securely)
- They can run it from their own machines
- All notifications go to same Discord channel

## Setup & Configuration

### Do I need to know how to code?
**No coding required!**
You only need to:
1. Copy/paste commands from the docs
2. Edit a config file with your server details
3. Run test commands

If you can use FileZilla, you can use this monitor.

### What Python version do I need?
**Python 3.7 or higher**
Check your version:
```bash
python --version
# or
python3 --version
```

Most modern systems have Python 3.7+ already installed.


### Can I monitor multiple servers?
**Not directly with one installation.**

**Workaround options:**
**Option 1: Multiple installations**
```bash
# Create separate directories
FS25-Mod-Monitor-Server1/
FS25-Mod-Monitor-Server2/

# Each with own config.py pointing to different servers
# Each with different Discord webhook (or same one)
```

**Option 2: Run sequentially**
```bash
# Manually edit config.py to switch servers
# Or create config-server1.py, config-server2.py
# Copy the one you want to config.py before running
```

**Future feature:** Native multi-server support may be added later.

### Can I use the same Discord webhook for multiple servers?
**Yes!** All notifications will go to the same channel.

**To distinguish servers:**
- Use different Discord channels (different webhooks)
- Or wait for future update to add server name to notifications


## How It Works

### How often does it check for changes?
**It checks whenever you run it.** Common schedules:
- **Hourly** (most common) - Checks every hour at :00
- **Every 30 minutes** - More frequent updates
- **Every 2-3 hours** - Less frequent, good for servers with few changes
- **Manual only** - You run it when you want

You control the frequency via scheduled task settings.

### Does it notify about ALL changes?
**Only changes since last run.**
First run creates a baseline. Future runs compare against baseline and notify on:
- ✅ New mods added
- ✅ Existing mods removed
- ✅ Existing mods updated (version or size changed)

**Does NOT notify about:**
- ❌ Unchanged mods
- ❌ Files that aren't .zip mods

### What if I don't change mods often?
**That's fine!** The monitor only sends notifications when changes are detected.
If nothing changes:
- Script runs silently
- No Discord notification
- No spam

You could check once a day, or even less frequently.

### Can it tell me WHO made the change?
**No, not directly.** The monitor detects WHAT changed, not WHO changed it.
**Workarounds:**
- Coordinate in Discord: "I just uploaded X mod"
- Check server logs if your provider offers them
- Use FTP client logs if everyone uses their own account

## Notifications

### Why didn't I get a notification?
**Common reasons:**
1. **First run** - Creates baseline, doesn't notify (normal)
2. **Nothing changed** - Only notifies on changes (normal)
3. **Webhook deleted** - Create new webhook in Discord
4. **Script didn't run** - Check scheduled task
5. **Script had error** - Run manually to see errors

**Quick test:**
```bash
# Test Discord webhook
python run.py test-discord

# Make a change and run manually
python run.py run
```

### Why am I getting duplicate notifications?
**Cause:** `mod_state.json` is being deleted between runs
**Solution:** Don't delete `mod_state.json` unless you want to reset
**If it keeps happening:**
- Check scheduled task isn't deleting it
- Check file permissions (needs to be writable)
- Ensure you're running from same directory every time

### Can I change what the notifications look like?
**Not currently.** The notification format is hardcoded.
**What you CAN customize:**
- Which Discord channel (via webhook)
- How often notifications are sent (via schedule)
**Future enhancement:** Custom notification templates may be added.

### Can I get notifications somewhere other than Discord?
**Not yet.** Currently Discord-only.
**Future options being considered:**
- Email notifications
- Slack integration
- Telegram bot
- Webhook to any URL
**Workaround:** Use Discord's webhook forwarding features to bridge to other platforms.

## Technical Questions

### Where is my data stored?
**Locally in your project directory:**
- `config.py` - Your credentials (never uploaded to GitHub)
- `mod_state.json` - Current state of mods (auto-created)

**Not stored:**
- No cloud database
- No external services (except Discord for notifications)
- Everything runs locally or on your chosen host


### Is my FTP password secure?
**Yes, if you follow best practices:**
✅ `config.py` is gitignored (not uploaded to GitHub)  
✅ Only stored locally on your machine  
✅ Never transmitted except to your server via encrypted connection  

**Security tips:**
- Don't share config.py publicly
- Don't commit config.py to GitHub
- Use FTP-specific password (not main G-Portal account password)
- Consider SSH keys instead of password (when supported)

### What data does it send to Discord?
**Only mod change information:**
- Filename
- Mod title, version, author (from modDesc.xml)
- File size
- Change type (added/removed/updated)
- Timestamp

**Does NOT send:**
- Your FTP credentials
- Actual mod files
- Player data
- Server performance data
- Anything else

### Does it download all the mods?
**No!** It only:
- Lists files in mods folder (like FileZilla does)
- Downloads tiny modDesc.xml from each mod (< 10 KB)
- Never downloads entire mod files

**Bandwidth usage:** Minimal, even with 100+ mods.

## Troubleshooting

### The version shows "98" - what does that mean?
**That's a bug** (fixed in v2.1.1+)
**Cause:** Script was reading `descVersion` (format version) instead of `<version>` (mod version)
**Solution:**
```bash
# Update to latest version
python run.py update

# Or test the mod
python run.py test-mod /path/to/mod.zip
```

See [Common Issues](Common-Issues-and-Solutions#version-shows-98-instead-of-mod-version) for details.

### Connection works in FileZilla but not in the monitor - why?
**Common causes:**
**1. Different port**
```python
# FileZilla might use port 21 (FTP)
# Your config.py might have port 22 (SFTP)
# Update config.py to match FileZilla
```

**2. Different path**
```python
# Check exact path in FileZilla
# Update SFTP_MODS_PATH to match
```

**3. Python FTP library compatibility**
```bash
# Some servers need specific FTP settings
# Try both FTPS and plain FTP
```

### Tests pass but scheduled task doesn't work - why?
**Different environment or permissions**
**PythonAnywhere:**
- Free account: Only 1 task per day
- Need paid account for hourly tasks
**Local machine cron/Task Scheduler:**
- Check task is actually enabled
- Check task log for errors
- Ensure paths are absolute (not relative)

See [Common Issues](Common-Issues-and-Solutions#scheduled-task-not-running) for platform-specific solutions.

### Can I run it on mobile (phone/tablet)?
**Not directly.** Requires:
- Python 3.7+
- Command line access
- Ability to run scheduled tasks
**Workarounds:**
- Use PythonAnywhere (cloud service, access from any device)
- Remote into your PC/Raspberry Pi from mobile
- Set up, then monitor Discord notifications from mobile

## Advanced Usage
### Can I modify the code?
**Yes!** It's open source (MIT License).
You can:
- ✅ Fork the repository
- ✅ Modify for your needs
- ✅ Share modifications (encouraged!)
- ✅ Use commercially

**Please:**
- 🙏 Contribute improvements back via Pull Request
- 🙏 Give credit to original project
- 🙏 Share your cool modifications

### Can I contribute to the project?
**Yes! Contributions welcome!**
See [Contributing Guide](Contributing-Guide) for:
- How to report bugs
- How to suggest features
- How to submit code changes
- Coding standards

### What if I want a feature that doesn't exist?
**Options:**
1. **Request it** - [Open an issue](https://github.com/mattstub/FS25-Mod-Monitor/issues) describing the feature
2. **Build it yourself** - Fork and modify
3. **Sponsor it** - Offer bounty for someone to implement

Popular feature requests:
- Multi-server support
- Email notifications
- Web dashboard
- Mod conflict detection

### How do I update the monitor?
```bash
# If you cloned with Git
python run.py update

# Or manually
# 1. Download latest from GitHub
# 2. Replace fs25_mod_monitor.py
# 3. Keep your config.py (don't overwrite)
# 4. Test: python run.py test
```

## Platform-Specific

### PythonAnywhere - Do I need a paid account?
**For hourly monitoring: Yes** ($5/month)
**Free account limitations:**
- Only 1 scheduled task per day
- Limited CPU time
**Paid account benefits:**
- Unlimited scheduled tasks (hourly/every 30min/etc)
- More CPU time
- Better performance
**Alternative:** Use Raspberry Pi for free 24/7 monitoring.

### Raspberry Pi - Which model do I need?
**Any Raspberry Pi works:**
- Raspberry Pi Zero W - $10-15 (slowest, but adequate)
- Raspberry Pi 3/4 - $35-55 (recommended)
- Raspberry Pi 5 - $60+ (overkill but fastest)
**Requirements:**
- Python 3.7+ (comes with Raspberry Pi OS)
- Internet connection (WiFi or Ethernet)
- Power supply
- MicroSD card (8GB+)

### Windows - Can I hide the console window?
**Yes, for scheduled tasks:**

**Option 1: Use pythonw.exe**
```cmd
# In Task Scheduler, use:
pythonw.exe C:\path\to\run.py run
```

**Option 2: VBS Script**
```vbs
' Create run_hidden.vbs
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "python C:\path\to\run.py run", 0, True
```

Then schedule `run_hidden.vbs` instead.

### Mac - How do I run at startup?
**Use launchd:**
```bash
# Create launch agent
~/Library/LaunchAgents/com.fs25monitor.plist

# Add cron-like schedule
# See Mac scheduling guides for launchd syntax
```

Or use cron for simpler scheduling.

## Getting Help

### Where can I get help?
**In order of preference:**
1. **[FAQ](FAQ)** (this page) - Quick answers
2. **[Common Issues](Common-Issues-and-Solutions)** - Troubleshooting database
3. **[Documentation Wiki](https://github.com/mattstub/FS25-Mod-Monitor/wiki)** - Complete guides
4. **[GitHub Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)** - Search existing issues
5. **[GitHub Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)** - Ask questions
6. **Create new issue** - If problem not already covered

### What information should I include when asking for help?
**Always include:**
- What you tried to do
- What happened (exact error message)
- Output of `python run.py test`
- Your platform (Windows/Mac/Linux/PythonAnywhere)
- Python version (`python --version`)

**Never include:**
- Your actual passwords
- Your Discord webhook URL
- Your FTP credentials

### How do I report a bug?
**On GitHub:**
1. Go to [Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)
2. Search to see if already reported
3. Click "New Issue"
4. Use bug report template
5. Include all requested information

### Can I request a feature?
**Yes!** [Open a feature request](https://github.com/mattstub/FS25-Mod-Monitor/issues/new)
**Be specific:**
- What feature you want
- Why it would be useful
- How you envision it working
- Any alternatives you've considered

Popular requests get prioritized.

## Project Information

### Who made this?
Created by the FS25 community for the FS25 community.

**Contributors:**
- See [GitHub Contributors](https://github.com/mattstub/FS25-Mod-Monitor/graphs/contributors)

**Want to contribute?** See [Contributing Guide](Contributing-Guide)

### What's the license?
**MIT License** - Very permissive!
You can:
- ✅ Use commercially
- ✅ Modify
- ✅ Distribute
- ✅ Private use

Just:
- 📄 Include license and copyright notice
- 📄 No warranty provided

### Is there a roadmap?
**See [Changelog](Changelog)** for:
- Recent updates
- Current version
- Planned features
**See [Project Roadmap](Project-Roadmap)** for:
- Future Enhancements, Features
- Potential Enhancement Ideas

### How can I support the project?
**Ways to help:**
1. **⭐ Star the repository** on GitHub
2. **🐛 Report bugs** when you find them
3. **💡 Suggest features** via issues
4. **📝 Improve documentation** via pull requests
5. **💬 Help others** in Discussions/Issues
6. **🔧 Contribute code** via pull requests
7. **📢 Share** with your FS25 friends

**Every contribution helps!**

## Still Have Questions?

- 📖 **Read the docs:** [Full Documentation](Home)
- 🔧 **Troubleshooting:** [Common Issues](Common-Issues-and-Solutions)
- 💬 **Ask the community:** [GitHub Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)
- 🐛 **Report bugs:** [GitHub Issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)

**Didn't find your answer?** [Ask in Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions) and we'll add it to this FAQ!
