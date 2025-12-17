# Your First Run
Now that you've installed and configured the monitor, let's understand what happens when you run it and how to test it with actual mod changes.

## Understanding the Monitor
The monitor works by:
1. **Connecting** to your server via FTP/SFTP
2. **Scanning** all .zip files in the mods folder
3. **Extracting** metadata from each mod's modDesc.xml
4. **Comparing** against the last known state
5. **Notifying** Discord if anything changed

## Your Baseline Run
When you first ran `python run.py run`, the monitor:
- ✅ Created `mod_state.json` with current mods
- ✅ Didn't send any Discord notifications (nothing to compare against)
- ✅ Established a baseline for future comparisons

**This is expected!** Future runs will detect changes.

## Testing with a Real Change
Let's make a change and see the monitor detect it:

### Option 1: Add a Mod
1. **Download a test mod** (or use any existing mod)
2. **Upload it** to your server via FileZilla or G-Portal web interface
3. **Run the monitor:**
   ```bash
   python run.py run
   ```

**Expected output:**
```
FS25 Mod Monitor - Starting Check
✓ Connected to 144.126.153.89 (using FTP)
  Scanning: FS25_TestMod.zip
  ...
✓ Found 16 mods

✓ Detected 1 change(s)
  - ADDED: FS25_TestMod.zip

✓ Discord notification sent (1 changes)
✓ Connection closed
```

**In Discord, you'll see:**
```
🚜 Farming Simulator 25 - Mod Changes Detected

✅ [ADDED] FS25_TestMod.zip
Title: Test Mod Name
Version: 1.0.0.0
Author: Mod Creator
Size: 12.34 MB

📊 Current Server Status
Total Mods on Server: 16
Total Size: 1.25 GB

Checked at 2024-12-16 03:00 PM
```

### Option 2: Remove a Mod
1. **Remove a mod** from your server (via FileZilla or G-Portal)
2. **Run the monitor:**
   ```bash
   python run.py run
   ```

**In Discord, you'll see:**
```
🗑️ [REMOVED] FS25_OldMod.zip
Title: Old Mod Name
Version: 1.0.0.0
Author: Creator Name
Size: 8.45 MB

📊 Current Server Status
Total Mods on Server: 14
Total Size: 1.15 GB
```

### Option 3: Update a Mod
1. **Replace an existing mod** with a newer version (same filename, different content)
2. **Run the monitor:**
   ```bash
   python run.py run
   ```

**In Discord, you'll see:**
```
🔄 [UPDATED] FS25_ModName.zip
Title: Mod Display Name
Version: 1.1.0.0 (was 1.0.0.5)
Author: Mod Creator
Size: 52.00 MB

📊 Current Server Status
Total Mods on Server: 15
Total Size: 1.32 GB
```

## What Each Notification Shows
Every Discord notification includes:

| Field | Description | Example |
|-------|-------------|---------|
| **Type** | What happened | ✅ ADDED / 🗑️ REMOVED / 🔄 UPDATED |
| **Filename** | Actual file name | `FS25_JohnDeere.zip` |
| **Title** | Display name from mod | `John Deere 8R Series` |
| **Version** | Mod version number | `1.0.0.2` |
| **Author** | Mod creator(s) | `GIANTS Software` |
| **Size** | File size | `45.23 MB` |
| **Total Mods** | Current count on server | `24` |
| **Total Size** | Combined size of all mods | `1.23 GB` |
| **Timestamp** | When check occurred | `2024-12-16 03:00 PM` |

## Understanding the State File
The monitor creates `mod_state.json` to track mods between runs.

**Example content:**
```json
{
  "FS25_JohnDeere.zip": {
    "title": "John Deere 8R Series",
    "version": "1.0.0.2",
    "author": "GIANTS Software",
    "filesize": 47456789
  },
  "FS25_Map.zip": {
    "title": "Midwest Farming Map",
    "version": "1.1.0.0",
    "author": "MapMaker",
    "filesize": 156789012
  }
}
```

> ⚠️ **Don't manually edit this file!** The monitor updates it automatically.

### When to Delete mod_state.json
Delete it to "reset" the monitor:
- When migrating to a new server
- If you want to rebuild the baseline
- If the file gets corrupted

Simply delete it and run the monitor again to rebuild.

## Silent Operation
**Important:** The monitor only notifies when changes are detected.
If you run it and nothing changed:
```
✓ Found 15 mods
✓ No changes detected
```

**No Discord notification is sent.** This is by design! You won't get spammed with "nothing changed" messages.

## Recommended Testing Workflow
Before deploying to automatic scheduling:

### 1. Test Addition
```bash
# Add a test mod to server
python run.py run
# Verify Discord notification appears
```

### 2. Test Removal
```bash
# Remove the test mod from server
python run.py run
# Verify removal notification appears
```

### 3. Test Update
```bash
# Replace a mod with newer version
python run.py run
# Verify update notification shows version change
```

### 4. Test No Changes
```bash
# Don't change anything
python run.py run
# Verify NO notification is sent
```

## Common First-Run Issues

### No Discord Notification on First Run
**This is normal!** First run creates the baseline. Make a change and run again.

### "Found 0 mods"
**Check:**
- Is SFTP_MODS_PATH correct in config.py?
- Are there actually .zip files in that folder?
- Can you see them via FileZilla?

### Discord Shows Version "98" or "Unknown"
**Issue:** Mod parsing problem
**Solution:** Test the specific mod:
```bash
python run.py test-mod /path/to/problem_mod.zip
```
See [Testing Your Setup](Testing-Your-Setup) for details.

### Multiple Notifications for Same Mod
**Cause:** State file was deleted between runs
**Solution:** Normal after first run. Won't happen again unless you delete mod_state.json.

## Next Steps
Now that you understand how it works:

✅ **Set up automatic monitoring:** [Scheduling & Automation](Scheduling-and-Automation)  
✅ **Learn all commands:** [Using Commands](Using-Commands)  
✅ **Customize settings:** [Configuration Options](Configuration-Options)  
✅ **Troubleshoot issues:** [Testing Your Setup](Testing-Your-Setup)  


## Quick Reference

```bash
# Run monitor once
python run.py run

# Test everything
python run.py test

# Check current status
python run.py status

# View configuration
cat config.py

# View current state
cat mod_state.json
```

**Ready to automate?** See [Scheduling & Automation](Scheduling-and-Automation) →
