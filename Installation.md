## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/fs25-mod-monitor.git
cd fs25-mod-monitor
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Credentials

```bash
# Copy the example config
cp config.example.py config.py

# Edit config.py with your actual credentials
nano config.py  # or use your preferred editor
```

Fill in your:

- G-Portal SFTP connection details
- Discord webhook URL
- Mods folder path

### 4. Test the Script

```bash
python3 fs25_mod_monitor.py
```

First run creates a baseline - subsequent runs will detect changes.