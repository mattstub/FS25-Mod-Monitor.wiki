# Testing Your Setup
Verify that all components of the FS25 Mod Monitor are working correctly before deploying to automatic monitoring.

## Quick Test (Recommended)
Test everything at once:

```bash
python run.py test
```

This runs all tests automatically and shows results for:
1. ✅ FTP/SFTP connection
2. ✅ Discord webhook
3. ✅ Mod folder access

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

If all tests pass ✅, you're ready to go! If not, see individual test sections below.

## Individual Component Tests
Test specific components when troubleshooting or setting up:

### 1. Connection Testing
**Test FTP/SFTP connection to your server:**
```bash
python run.py test-ftp
```

**What it tests:**
- Can connect to server with your credentials
- Can access the mods directory
- Can list files in mods folder

**Expected output:**
```
Testing FTP/SFTP connection...
✓ Connected to 144.126.153.89 (using FTP)
✓ Can access mods directory: /mods
📁 Files in /mods:
  - FS25_JohnDeere.zip
  - FS25_Map.zip
  - FS25_Tractor.zip
  ... and 12 more .zip files

✓ Found 15 mod files (.zip)
```

**Common issues:**
| Error | Cause | Fix |
|-------|-------|-----|
| Connection refused | Wrong host/port | Verify SFTP_HOST and SFTP_PORT in config.py |
| Authentication failed | Wrong credentials | Check SFTP_USERNAME and SFTP_PASSWORD |
| Directory not found | Wrong path | Verify SFTP_MODS_PATH (use FileZilla to check) |
| Found 0 mods | Empty folder or wrong path | Check if mods exist via FileZilla |

### 2. Discord Testing
**Test Discord webhook integration:**
```bash
python run.py test-discord
```

**What it tests:**
- Webhook URL is valid
- Can send simple messages
- Can send formatted embeds (like mod notifications)

**Expected output:**
```
Testing Discord webhook...
✓ Simple message sent successfully!
✓ Embed sent successfully!

✓ WEBHOOK IS WORKING CORRECTLY!
```

**You should see in Discord:**
- Test message: "✅ Test message from FS25 Mod Monitor - webhook is working!"
- Test embed with sample mod information

**Common issues:**
| Error | Cause | Fix |
|-------|-------|-----|
| 400 Bad Request | Invalid webhook URL | Re-copy webhook URL from Discord |
| 404 Not Found | Webhook deleted | Create new webhook in Discord |
| Webhook URL incomplete | Copy/paste error | Verify URL starts with https://discord.com/api/webhooks/ |

**Creating a new webhook:**
1. Discord → Right-click channel → Edit Channel
2. Integrations → Webhooks → New Webhook
3. Copy Webhook URL
4. Update DISCORD_WEBHOOK_URL in config.py

### 3. Mod Parser Testing
**Test mod metadata extraction:**
```bash
python run.py test-mod /path/to/mod.zip
```

**What it tests:**
- Can open and read .zip file
- Can extract modDesc.xml
- Can parse title, version, author
- Validates parsing is correct

**Example:**
```bash
python run.py test-mod ~/Downloads/FS25_TestMod.zip
```

**Expected output:**
```
Testing mod parser...
============================================================
📦 Filename: FS25_TestMod.zip
📏 File Size: 45.23 MB
📄 modDesc.xml Location: modDesc.xml

------------------------------------------------------------
EXTRACTED METADATA (What Discord will show)
------------------------------------------------------------

✅ Title: Test Mod Name
✅ Version: 1.0.0.2
✅ Author: Mod Creator

------------------------------------------------------------
VALIDATION CHECKS
------------------------------------------------------------
  ✅ Title extracted successfully
  ✅ Version extracted successfully
  ✅ Author extracted successfully
  ✅ Version is different from descVersion (correct)
```

**When to use:**
- Downloaded a new mod → test before uploading to server
- Mod showing wrong version in Discord → diagnose the issue
- Want to see mod details without uploading

**Common issues:**
| Issue | Meaning | Fix |
|-------|---------|-----|
| modDesc.xml not found | Invalid mod file | Verify it's a real FS25 mod |
| Version: Unknown | Missing `<version>` tag | Mod poorly packaged, may still work |
| Version: 98 | Parser bug | Update monitor to v2.1.1+ |
| Title shows filename | Missing `<title>` tag | Mod will work but display filename |

See [Mod Parser Testing Guide](https://github.com/mattstub/FS25-Mod-Monitor/wiki/Mod-Parser-Testing) for advanced usage.

## Complete Test Workflow
Before going to production, run through this checklist:

### Pre-Deployment Checklist
```bash
# 1. Test all components
python run.py test
# Expected: All ✅

# 2. Check configuration
python run.py status
# Expected: Shows your server details

# 3. Run monitor once manually
python run.py run
# Expected: Connects, scans mods, creates baseline

# 4. Make a test change
# Upload or remove a mod via FileZilla

# 5. Run monitor again
python run.py run
# Expected: Detects change, sends Discord notification

# 6. Verify notification in Discord
# Expected: See notification with change details
```

If all steps pass ✅, you're ready to schedule automatic monitoring!

## Interpreting Test Results

### All Tests Pass ✅
```
✓ Connected to 144.126.153.89 (using FTP)
✓ Can access mods directory!
✓ Found 15 mod files (.zip)
✓ Simple message sent successfully!
✓ Embed sent successfully!
✓ All tests complete!
```

**You're ready!** Proceed to [Scheduling & Automation](Scheduling-and-Automation).

### Partial Failure ⚠️
```
✓ Connected to 144.126.153.89 (using FTP)
✓ Can access mods directory!
✓ Found 15 mod files (.zip)
✗ Discord notification failed: 400
```

**One component failed.** Fix that specific component:
- Connection issues → Check config.py FTP settings
- Discord issues → Verify webhook URL
- Then re-test

### Complete Failure ❌
```
✗ FTP Connection failed: Connection refused
```

**Configuration issue.** Double-check:
1. SFTP_HOST is correct (IP or hostname)
2. SFTP_PORT is correct (21 for FTP, 22 for SFTP)
3. Credentials are correct (username/password)
4. Server is online

## Advanced Testing

### Testing Specific Scenarios

#### Test with problematic mod
```bash
# Download a mod that's been showing wrong info
python run.py test-mod problem_mod.zip

# Check validation section for issues
```

#### Test connection from different location
```bash
# Useful if deploying to cloud (PythonAnywhere)
# Upload config.py to test environment
python run.py test-ftp
```

#### Test multiple mods at once
```bash
# Test entire mods folder
python test_mod_parser.py mods/*.zip > test_results.txt

# Review results
cat test_results.txt | grep "WARNING\|ERROR"
```

### Testing After Updates
After updating the monitor:

```bash
# 1. Pull updates
python run.py update

# 2. Test everything still works
python run.py test

# 3. Run once to verify
python run.py run
```

## Troubleshooting Tests

### Test hangs or freezes
**Cause:** Network timeout or large mod file
**Solution:**
- Press Ctrl+C to cancel
- Check internet connection
- Try with smaller mod files first

### "No module named..." error
**Cause:** Missing Python dependencies
**Solution:**
```bash
python run.py install
```

### Tests pass but monitor doesn't work
**Cause:** Different issue (not connection/Discord)
**Solution:**
1. Run monitor with verbose output:
   ```bash
   python fs25_mod_monitor.py
   ```
2. Check error messages
3. See [Common Issues](Common-Issues-and-Solutions)

## Next Steps
✅ **All tests passing?**
- Set up automatic monitoring: [Scheduling & Automation](Scheduling-and-Automation)
- Learn the commands: [Using Commands](Using-Commands)
❌ **Tests failing?**
- See [Common Issues & Solutions](Common-Issues-and-Solutions)
- Check [FAQ](FAQ)
- Open an issue on [GitHub](https://github.com/mattstub/FS25-Mod-Monitor/issues)

**Quick Reference:**
```bash
python run.py test           # Test everything
python run.py test-ftp       # Test connection only
python run.py test-discord   # Test Discord only
python run.py test-mod FILE  # Test mod parser
python run.py status         # Check config
```

**Need more help?** See [Common Issues & Solutions](Common-Issues-and-Solutions) →
