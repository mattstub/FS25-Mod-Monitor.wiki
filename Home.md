# FS25 Mod Monitor
Automatically track mod changes on your Farming Simulator 25 server with Discord notifications.

## What It Does
🔍 **Monitors** your FS25 server's mods folder via FTP/SFTP  
📊 **Detects** when mods are added, removed, or updated  
💬 **Notifies** your Discord channel with detailed information  
📈 **Tracks** mod versions, authors, file sizes, and server totals  

## Example Discord Notification
```
🚜 Farming Simulator 25 - Mod Changes Detected
✅ [ADDED] FS25_JohnDeere8R.zip
Title: John Deere 8R Series
Version: 1.0.0.2
Author: GIANTS Software
Size: 45.23 MB
📊 Current Server Status
Total Mods on Server: 24
Total Size: 1.23 GB
Checked at 2024-12-16 02:00 PM
```

## Quick Start

**New to the project?** Follow these steps:
1. **[Installation & Setup](Installation-and-Setup)** - Get the monitor installed and configured
2. **[Your First Run](Your-First-Run)** - Test your setup and run the monitor
3. **[Understanding Notifications](Understanding-Discord-Notifications)** - Learn what the notifications mean

**Already set up?** Jump to:
- [Using Commands](Using-Commands) - Task runner quick reference
- [Common Issues](Common-Issues-and-Solutions) - Troubleshooting help

## Key Features

### 🚀 Easy to Use
- **One-command setup:** `python run.py setup`
- **Simple testing:** `python run.py test`
- **Automated monitoring:** Runs hourly via scheduled tasks

### 🔒 Secure
- Credentials stored separately from code
- GitHub-ready with proper .gitignore

### 🛠️ Developer Friendly
- Professional task runner system
- Comprehensive testing tools
- Full Git integration
-  Well-documented codebase

### 🌐 Platform Support
- ✅ PythonAnywhere (cloud hosting)
- ✅ Raspberry Pi (24/7 local)
- ✅ Windows, Mac, Linux (local)
- ✅ Works with G-Portal and other hosting providers

## How It Works
```
┌─────────────┐
│  Your PC    │
└──────┬──────┘
       │ (1) Upload/Remove Mod
       ▼
┌─────────────────┐
│  FS25 Server    │ ◄─── (2) Monitor checks hourly
│  (G-Portal)     │      via FTP/SFTP
└────────┬────────┘
         │ (3) Changes detected
         ▼
┌─────────────────┐
│  Discord        │
│  Notification   │ ◄─── (4) Team notified
└─────────────────┘
```

1. You or friends upload/remove mods via FileZilla, G-Portal web interface, etc.
2. Monitor checks server every hour (or your custom interval)
3. Changes detected: mod added, removed, or version updated
4. Discord notification sent with full details
5. Everyone stays in sync!

## Documentation

### 📖 Getting Started
- [Installation & Setup](Installation-and-Setup)
- [Your First Run](Your-First-Run)
- [Understanding Discord Notifications](Understanding-Discord-Notifications)

### 📘 User Guide
- [Using Commands](Using-Commands)
- [Configuration Options](Configuration-Options) ****
- [Scheduling & Automation](Scheduling-and-Automation) ****

### 🔧 Deployment Options
- [PythonAnywhere Setup](PythonAnywhere-Setup) ****
- [Raspberry Pi Setup](Raspberry-Pi-Setup) ****
- [Local Machine Setup](Local-Machine-Setup) ****

### 🧪 Testing & Troubleshooting
- [Testing Your Setup](Testing-Your-Setup)
- [Common Issues & Solutions](Common-Issues-and-Solutions)
- [FAQ](FAQ)

### 👥 For Contributors
- [Contributing Guide](Contributing-Guide)
- [Development Workflow](Development-Workflow)
- [Project Roadmap](Project-Roadmap)

### 📋 Reference
- [Command Reference](Command-Reference)
- [Changelog](Changelog)
- [modDesc.xml Structure](modDesc-Structure)

## Support
**Need help?**
- 💬 Check [Common Issues & Solutions](Common-Issues-and-Solutions)
- ❓ Read the [FAQ](FAQ)
- 🐛 [Report a bug](https://github.com/mattstub/FS25-Mod-Monitor/issues)
- 💡 [Request a feature](https://github.com/mattstub/FS25-Mod-Monitor/issues)
- 🗣️ [Join discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)

## Project Stats
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.7+-blue.svg)
![Version](https://img.shields.io/badge/version-2.1.1-green.svg)

**Latest Release:** v2.1.1 - [See Changelog](Changelog)

**Ready to get started?** Head to [Installation & Setup](Installation-and-Setup) →
