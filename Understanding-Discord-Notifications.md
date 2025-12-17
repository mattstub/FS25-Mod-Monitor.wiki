# Understanding Discord Notifications
Learn what each Discord notification means and how to interpret the information.

## What Gets Notified
The monitor **only sends notifications when changes are detected**. You won't get hourly "nothing changed" messages.

### Changes that trigger notifications:
- ✅ **Mod Added** - New mod appears on server
- 🗑️ **Mod Removed** - Mod deleted from server
- 🔄 **Mod Updated** - Existing mod replaced with different version

## Notification Structure
Every notification follows this format:

```
🚜 Farming Simulator 25 - Mod Changes Detected

[CHANGE TYPE] Filename.zip
Title: Mod Display Name
Version: X.X.X.X
Author: Creator Name
Size: XX.XX MB

📊 Current Server Status
Total Mods on Server: XX
Total Size: X.XX GB

Checked at YYYY-MM-DD HH:MM AM/PM
```

## Field Explanations

### Change Type Header
| Icon | Type | Meaning |
|------|------|---------|
| ✅ | **[ADDED]** | New mod uploaded to server |
| 🗑️ | **[REMOVED]** | Mod deleted from server |
| 🔄 | **[UPDATED]** | Mod replaced with different version |

### Filename
The actual .zip file name on your server.

**Example:** `FS25_JohnDeere8R.zip`

> 💡 This is the file you'd see in FileZilla or G-Portal file manager

### Title
The display name extracted from the mod's modDesc.xml file.

**Example:** `John Deere 8R Series`

> 💡 This is what players see in-game

### Version
The mod's version number from modDesc.xml.

**Example:** `1.0.0.2`

For updates, shows both versions:
```
Version: 1.1.0.0 (was 1.0.0.5)
```

> ⚠️ Should NOT be "98" or "Unknown" - see [troubleshooting](#troubleshooting-notifications)

### Author
The mod creator(s) listed in modDesc.xml.

**Example:** `GIANTS Software` or `Iconik, Canada FS`

### Size
Individual mod file size in human-readable format.

**Examples:**
- `45.23 MB`
- `2.34 GB`
- `156.78 KB`

### Current Server Status
Shows aggregate statistics after the change:

**Total Mods on Server:** Count of all .zip files in mods folder  
**Total Size:** Combined size of all mods

**Example:**
```
Total Mods on Server: 24
Total Size: 1.23 GB
```

> 💡 Use this to track if you're approaching server storage limits

### Timestamp
When the monitor performed the check (not when mod was uploaded).

**Format:** `YYYY-MM-DD HH:MM AM/PM`

## Example Notifications

### Example 1: Mod Added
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

**What happened:** Someone uploaded a new John Deere tractor mod. Server now has 24 mods total.

### Example 2: Mod Removed
```
🚜 Farming Simulator 25 - Mod Changes Detected

🗑️ [REMOVED] FS25_OldTractor.zip
Title: Vintage Tractor Pack
Version: 1.0.0.0
Author: ModderName
Size: 12.56 MB

📊 Current Server Status
Total Mods on Server: 23
Total Size: 1.21 GB

Checked at 2024-12-16 03:00 PM
```

**What happened:** The Vintage Tractor Pack was deleted. Server now has 23 mods, saving 12.56 MB.

### Example 3: Mod Updated
```
🚜 Farming Simulator 25 - Mod Changes Detected

🔄 [UPDATED] FS25_MapExtension.zip
Title: Midwest Farming Map
Version: 1.1.0.0 (was 1.0.0.5)
Author: MapMaker Studios
Size: 156.78 MB

📊 Current Server Status
Total Mods on Server: 23
Total Size: 1.35 GB

Checked at 2024-12-16 04:00 PM
```

**What happened:** The map mod was updated from v1.0.0.5 to v1.1.0.0. File is now larger (was ~145 MB).

### Example 4: Multiple Changes
```
🚜 Farming Simulator 25 - Mod Changes Detected

✅ [ADDED] FS25_NewHarvester.zip
Title: Super Harvester 9000
Version: 2.1.0.0
Author: HarvestMods
Size: 34.12 MB

🗑️ [REMOVED] FS25_OldPlow.zip
Title: Classic Plow
Version: 1.0.0.0
Author: PlowPro
Size: 8.45 MB

🔄 [UPDATED] FS25_CropTypes.zip
Title: Extended Crop Types
Version: 3.2.1.0 (was 3.2.0.0)
Author: CropModder
Size: 2.34 MB

📊 Current Server Status
Total Mods on Server: 24
Total Size: 1.38 GB

Checked at 2024-12-16 05:00 PM
```

**What happened:** Three changes in one session - added harvester, removed old plow, updated crop types.

## Notification Colors
Discord embeds are color-coded:
| Color | When Used |
|-------|-----------|
| 🟢 Green | At least one mod added (positive change) |
| 🟠 Orange | Only removals or updates (neutral/negative) |

## Reading Between the Lines

### Detecting Issues
#### Version shows "Unknown"
```
Version: Unknown
```
**Problem:** Mod's modDesc.xml missing `<version>` tag  
**Impact:** Can't detect version updates  
**Fix:** See [troubleshooting](#troubleshooting-notifications)

#### Version shows "98"
```
Version: 98
```
**Problem:** Parser bug (fixed in v2.1.1+) or malformed modDesc.xml  
**Impact:** Wrong version displayed  
**Fix:** Update monitor to v2.1.1+ or test mod with `python run.py test-mod`

#### Title shows filename
```
Title: FS25_SomeMod
```
**Problem:** Mod's modDesc.xml missing `<title>` tag  
**Impact:** Less user-friendly display  
**Note:** Still works, just not pretty

#### Author shows "Unknown"
```
Author: Unknown
```
**Problem:** Mod's modDesc.xml missing `<author>` tag  
**Impact:** Can't credit mod creator  
**Note:** Common with older or poorly-packaged mods

### Understanding Updates
#### Version number increased
```
Version: 1.1.0.0 (was 1.0.0.0)
```
**Meaning:** Mod was legitimately updated to newer version

#### Version number decreased
```
Version: 1.0.0.0 (was 1.1.0.0)
```
**Meaning:** Someone downgraded the mod (possibly due to bugs in newer version)

#### File size changed significantly
```
Size: 85.00 MB  (was 45.00 MB)
```
**Meaning:** Major content addition (new features, higher-res textures, etc.)

#### Same version, different size
```
Version: 1.0.0.0 (was 1.0.0.0)
Size: 45.20 MB (was 45.00 MB)
```
**Meaning:** Mod was repackaged without version bump (mod creator didn't update version tag)

## Troubleshooting Notifications

### No Notification Received
**Possible causes:**
1. **No changes made** - Monitor only notifies on changes
2. **Discord webhook deleted** - Check Discord integration settings
3. **Monitor didn't run** - Check scheduled task is active
4. **Error occurred** - Check monitor output for errors

**How to test:**
```bash
# Test Discord webhook
python run.py test-discord

# Run monitor manually and check output
python run.py run
```

### Wrong Information Displayed
**Version shows "98":**
1. Update to monitor v2.1.1 or later
2. Test mod: `python run.py test-mod /path/to/mod.zip`
3. If still wrong, mod's modDesc.xml may be malformed

**Title/Author wrong:**
1. Test mod: `python run.py test-mod /path/to/mod.zip`
2. Check what's extracted vs. what's expected
3. May need to open modDesc.xml manually to verify

**File size wrong:**
1. Rare - usually accurate
2. May indicate FTP/SFTP transfer issue
3. Verify file size via FileZilla

### Duplicate Notifications
**Cause:** mod_state.json was deleted or corrupted between runs
**Solution:**
- Don't delete mod_state.json unless intentional
- If corrupted, delete it and let monitor rebuild
- You'll get one round of "all mods added" notifications, then normal operation

## Notification Timing

### When Notifications Are Sent
Notifications are sent **immediately** when the monitor detects changes.

**Example timeline:**
```
2:00 PM - Monitor runs (scheduled)
2:00 PM - Detects mod added
2:00 PM - Sends Discord notification ✅
```

### Delay Between Upload and Notification
The delay depends on your monitoring schedule:

**Hourly monitoring:**
- Upload mod at 2:15 PM
- Monitor runs at 3:00 PM
- Notification at 3:00 PM
- **Delay: Up to 1 hour**

**Every 30 minutes:**
- Upload mod at 2:15 PM
- Monitor runs at 2:30 PM
- Notification at 2:30 PM
- **Delay: Up to 30 minutes**

> 💡 To get instant notification, run manually: `python run.py run`

## Best Practices

### Channel Organization
**Dedicated mod-changes channel:**
```
#mod-changes (monitor notifications only)
#general (regular chat)
#tech-support (help requests)
```
**Benefits:**
- Easy to find mod history
- No chat mixed with notifications
- Can mute if you don't need constant updates

### Team Communication
**When you see a notification:**
1. Acknowledge in #general if coordinating with team
2. Test new mods before using in-game
3. Alert team if removing critical mods

**Example:**
```
Discord notification: ✅ [ADDED] FS25_NewMap.zip

You in #general: "Just added the new Midwest map, 
                 restarting server in 5 minutes"
```

### Historical Tracking
**Discord notifications provide:**
- Complete history of all mod changes
- Audit trail (who uploaded what, when)
- Version tracking over time

**Use Discord search to find:**
- "When did we add the John Deere mod?" → Search "John Deere ADDED"
- "What version of the map are we on?" → Search "Midwest Farming"
- "What mods were removed this week?" → Search "REMOVED" + date filter

## Next Steps
- **Test notifications:** [Your First Run](Your-First-Run)
- **Customize monitoring:** [Configuration Options](Configuration-Options)
- **Troubleshoot issues:** [Common Issues & Solutions](Common-Issues-and-Solutions)
- **Automate checks:** [Scheduling & Automation](Scheduling-and-Automation)

**Questions about a specific notification?** See [FAQ](FAQ) or [Common Issues](Common-Issues-and-Solutions)
