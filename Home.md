# FS25 Mod Monitor 🚜

Automated monitoring system for Farming Simulator 25 server mods. Tracks mod additions, removals, and updates via SFTP and posts detailed notifications to Discord. The tool came from a simple need to track any changes on a dedicated server so it could be communicated with the members using the server so they could pull down small batches of changes instead of constantly hunting for the changes.

## What Gets Tracked

For each mod change, the monitor reports:
- **Change Type**: Added ✅ / Removed 🗑️ / Updated 🔄
- **Mod Title**: Extracted from modDesc.xml
- **Version**: Current version (shows previous version for updates)
- **Author**: Mod creator
- **File Size**: Individual mod size
- **Timestamp**: When the change was detected

Plus a summary showing:
- Total number of mods on server
- Combined size of all mods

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

Please utilize this Wiki for installation, deployment and help with issues.