## Deployment Options

### Option A: PythonAnywhere (Recommended for Cloud)

1. Sign up at https://www.pythonanywhere.com
2. Upgrade to $5/month tier for hourly scheduled tasks
3. Upload files via "Files" tab
4. Install dependencies in Bash console: `pip3 install --user -r requirements.txt`
5. Create scheduled task in "Tasks" tab:
   - **Command**: `python3 /home/YOUR_USERNAME/fs25_mod_monitor.py`
   - **Hour**: Leave blank (every hour)
   - **Minute**: `0`

### Option B: Raspberry Pi (24/7 Local Monitoring)

1. Clone repository to your Pi
2. Install dependencies: `pip3 install -r requirements.txt`
3. Add to crontab for hourly execution:
   ```bash
   crontab -e
   # Add this line:
   0 * * * * /usr/bin/python3 /path/to/fs25_mod_monitor.py
   ```

### Option C: Local Machine

Run manually or use Task Scheduler (Windows) / cron (Mac/Linux) to schedule hourly checks.