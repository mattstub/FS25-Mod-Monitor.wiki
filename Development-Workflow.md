# Development Workflow
Technical guide for developers working on the FS25 Mod Monitor.

## Prerequisites
Before you start developing:
- ✅ Python 3.7 or higher
- ✅ Git installed
- ✅ GitHub account
- ✅ Text editor or IDE (VS Code, PyCharm, etc.)
- ✅ FTP/SFTP server for testing (or use test mocks)

## Initial Setup

### 1. Fork and Clone
**Fork the repository:**
1. Go to [github.com/mattstub/FS25-Mod-Monitor](https://github.com/mattstub/FS25-Mod-Monitor)
2. Click "Fork" button
3. Choose your account

**Clone your fork:**
```bash
git clone https://github.com/YOUR-USERNAME/FS25-Mod-Monitor.git
cd FS25-Mod-Monitor
```

**Add upstream remote:**
```bash
git remote add upstream https://github.com/mattstub/FS25-Mod-Monitor.git

# Verify remotes
git remote -v
# Should show:
# origin    https://github.com/YOUR-USERNAME/FS25-Mod-Monitor.git (fetch)
# origin    https://github.com/YOUR-USERNAME/FS25-Mod-Monitor.git (push)
# upstream  https://github.com/mattstub/FS25-Mod-Monitor.git (fetch)
# upstream  https://github.com/mattstub/FS25-Mod-Monitor.git (push)
```

### 2. Development Environment
**Create virtual environment (recommended):**
```bash
# Create venv
python -m venv venv

# Activate
# On Mac/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate

# You should see (venv) in your prompt
```

**Install dependencies:**
```bash
# Install required packages
pip install -r requirements.txt

# Verify installation
pip list
# Should see: paramiko, requests
```

**Create test configuration:**
```bash
# Copy example config
cp config.example.py config.py

# Edit with your test server credentials
# Or create a separate config-test.py for testing
```

### 3. IDE Setup

**VS Code:**
**Recommended extensions:**
- Python (Microsoft)
- Pylint
- GitLens
- Markdown All in One
**Settings (.vscode/settings.json):**
```json
{
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "autopep8",
    "python.formatting.autopep8Args": ["--max-line-length=100"],
    "editor.rulers": [100],
    "files.exclude": {
        "**/__pycache__": true,
        "**/*.pyc": true
    }
}
```

**PyCharm:**
**Configure Python interpreter:**
1. File → Settings → Project → Python Interpreter
2. Add → Virtualenv Environment
3. Select venv folder
**Enable PEP 8:**
1. File → Settings → Editor → Code Style → Python
2. Set line length to 100
3. Enable PEP 8 naming convention checks

## Project Structure
```
FS25-Mod-Monitor/
├── fs25_mod_monitor.py       # Main monitor script
├── config.example.py          # Template configuration
├── config.py                  # Your credentials (gitignored)
├── run.py                     # Task runner
├── Makefile                   # Unix task runner
├── test_connection.py         # FTP test utility
├── test_discord.py            # Discord test utility
├── test_mod_parser.py         # Mod parser test utility
├── requirements.txt           # Python dependencies
├── .gitignore                 # Git ignore rules
├── README.md                  # Main documentation
├── CHANGELOG.md               # Version history
├── CONTRIBUTING.md            # Contribution guide
├── LICENSE                    # MIT License
└── mod_state.json             # Runtime state (gitignored)
```

## Development Workflow

### Standard Feature Development
```bash
# 1. Sync with upstream
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# 2. Create feature branch
git checkout -b feature/add-email-notifications

# 3. Make changes
# Edit files...

# 4. Test your changes
python run.py test
python run.py run

# 5. Commit changes
git add .
git commit -m "feat: Add email notification support"

# 6. Push to your fork
git push origin feature/add-email-notifications

# 7. Create Pull Request on GitHub

# 8. After merge, clean up
git checkout main
git pull upstream main
git push origin main
git branch -d feature/add-email-notifications
```

### Working on Multiple Features
**Use separate branches:**
```bash
# Feature 1
git checkout -b feature/email-notifications
# Work on feature 1...
git push origin feature/email-notifications

# Feature 2 (start from main)
git checkout main
git checkout -b feature/slack-integration
# Work on feature 2...
git push origin feature/slack-integration

# Switch between features
git checkout feature/email-notifications
git checkout feature/slack-integration
```

### Keeping Branches Updated
**Sync with upstream main:**
```bash
# In your feature branch
git fetch upstream
git rebase upstream/main

# Or merge if rebase is problematic
git merge upstream/main

# Push updated branch (may need force push after rebase)
git push origin feature/your-feature --force-with-lease
```

## Testing Your Changes

### Quick Tests
**Run built-in tests:**
```bash
# Test everything
python run.py test

# Individual tests
python run.py test-ftp
python run.py test-discord
python run.py test-mod test_mods/sample.zip
```

### Manual Testing
**Test with real server:**
```bash
# 1. Configure config.py with real credentials

# 2. Test connection
python run.py test-ftp

# 3. Run monitor manually
python run.py run

# 4. Make a change on server (add/remove/update mod)

# 5. Run again to detect change
python run.py run

# 6. Verify Discord notification
```

### Testing Edge Cases
**Test scenarios:**
**Empty mods folder:**
```bash
# Remove all mods from test server
python run.py run
# Should report: Found 0 mods
```

**Large mod files:**
```bash
# Upload 500MB+ mod
python run.py run
# Should handle gracefully (only downloads modDesc.xml, not full file)
```

**Invalid mods:**
```bash
# Create test with:
# - Corrupted zip
# - Missing modDesc.xml
# - Malformed XML
python run.py test-mod broken_mod.zip
# Should report error gracefully
```

**Special characters:**
```bash
# Mods with names like:
# - FS25_Mod (Version 2.0).zip
# - FS25_Müller_Traktor.zip
# - FS25_Mod's_Stuff.zip
# Should handle without crashing
```

**Network issues:**
```bash
# Test with:
# - Wrong credentials
# - Unreachable server
# - Slow connection
# Should provide clear error messages
```

### Creating Test Cases
**Example test mod structure:**
```
test_mods/
├── valid_mod.zip              # Standard valid mod
├── no_version_mod.zip         # Missing <version> tag
├── no_title_mod.zip           # Missing <title> tag
├── malformed_xml_mod.zip      # Invalid XML syntax
├── no_moddesc_mod.zip         # Missing modDesc.xml entirely
└── non_english_mod.zip        # Only non-English title
```

**Create test mod:**
```bash
# Create minimal modDesc.xml
cat > modDesc.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<modDesc descVersion="98">
    <author>Test Author</author>
    <version>1.0.0.0</version>
    <title><en>Test Mod</en></title>
    <description><en><![CDATA[Test mod for development]]></en></description>
    <iconFilename>icon.dds</iconFilename>
    <multiplayer supported="true"/>
</modDesc>
EOF

# Create dummy icon
touch icon.dds

# Zip it
zip test_mod.zip modDesc.xml icon.dds

# Test it
python run.py test-mod test_mod.zip
```

## Code Style Guide

### Python Style (PEP 8)
**Imports:**
```python
# Standard library first
import os
import sys
from pathlib import Path

# Third-party packages
import paramiko
import requests

# Local modules
from config import SFTP_HOST, SFTP_PORT
```

**Function naming:**
```python
# Good: snake_case for functions
def extract_mod_info(zip_path):
    pass

def send_discord_notification(changes):
    pass

# Avoid: camelCase
def extractModInfo():  # ❌
    pass
```

**Constants:**
```python
# Good: UPPER_CASE for constants
DEFAULT_PORT = 21
MAX_RETRIES = 3
STATE_FILE = "mod_state.json"

# Avoid: lowercase
default_port = 21  # ❌
```

**String formatting:**
```python
# Good: f-strings (Python 3.6+)
message = f"Connected to {host}:{port}"

# Acceptable: .format()
message = "Connected to {}:{}".format(host, port)

# Avoid: % formatting
message = "Connected to %s:%s" % (host, port)  # ❌
```

**Line length:**
```python
# Maximum 100 characters
# If longer, break into multiple lines:

# Good
result = some_function(
    parameter1="value1",
    parameter2="value2",
    parameter3="value3"
)

# Or
message = (
    "This is a very long message that "
    "spans multiple lines for readability"
)
```

**Docstrings:**
```python
def parse_moddesc(xml_content):
    """
    Parse modDesc.xml content and extract metadata.
    
    Args:
        xml_content (str): String containing XML content
        
    Returns:
        dict: Dictionary containing:
            - title (str): Mod display name
            - version (str): Mod version number
            - author (str): Mod creator name
            
    Raises:
        ET.ParseError: If XML is malformed
    """
    # Implementation
    pass
```

## Git Best Practices

### Commit Messages
**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting (no code change)
- `refactor`: Code restructure (no feature change)
- `perf`: Performance improvement
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**

**Feature:**
```
feat(notifications): Add email notification support

- Add SMTP configuration options
- Implement email sending function
- Add email templates for add/remove/update
- Update documentation

Closes #45
```

**Bug fix:**
```
fix(parser): Read version from <version> tag instead of descVersion

Previously extract_mod_info() was reading the descVersion attribute
(which is always 98 for FS25) instead of the <version> element
containing the actual mod version.

Fixes #123
```

**Documentation:**
```
docs(wiki): Add troubleshooting guide for connection issues

- Add FTP vs SFTP troubleshooting
- Add authentication failure solutions
- Add network timeout debugging
```

**Refactor:**
```
refactor: Extract FTP logic into separate module

- Move FTP/SFTP connection code to ftp_handler.py
- Improve code organization
- No functionality changes
```

### Branching Strategy
**Branch naming:**
```
feature/descriptive-name      # New features
fix/issue-description         # Bug fixes
docs/what-youre-documenting   # Documentation
refactor/what-youre-changing  # Code restructure
test/what-youre-testing       # Adding tests
```

**Examples:**
```bash
git checkout -b feature/multi-server-support
git checkout -b fix/discord-400-error
git checkout -b docs/raspberry-pi-guide
git checkout -b refactor/connection-handler
git checkout -b test/mod-parser-edge-cases
```

### Before Pushing
**Pre-push checklist:**

```bash
# 1. Check what you're committing
git status
git diff

# 2. Test your changes
python run.py test

# 3. Check for debug code
grep -r "print(" *.py          # Remove debug prints
grep -r "import pdb" *.py      # Remove debugger imports

# 4. Check for credentials
grep -r "password" *.py        # Ensure no hardcoded passwords
grep -r "webhook" *.py         # Ensure no webhook URLs

# 5. Stage changes
git add .

# 6. Commit with good message
git commit -m "feat: Add awesome feature"

# 7. Push to your fork
git push origin feature/awesome-feature
```

## Creating Pull Requests

### Before Creating PR
**Checklist:**
- [ ] Code follows style guide
- [ ] All tests pass locally
- [ ] Tested on real server
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (for features/fixes)
- [ ] No credentials committed
- [ ] Commits have good messages

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Motivation and Context
Why is this change required? What problem does it solve?
If it fixes an open issue, please link to the issue here.

## How Has This Been Tested?
Please describe the tests you ran to verify your changes:

- [ ] Ran `python run.py test`
- [ ] Tested FTP connection
- [ ] Tested Discord notifications
- [ ] Tested on real server
- [ ] Tested edge cases
- [ ] Added test mods (if applicable)

## Screenshots (if applicable)
Include terminal output, Discord notifications, etc.

## Checklist
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] Any dependent changes have been merged and published
```

## Debugging

### Print Debugging
```python
# Add temporary debug prints
print(f"DEBUG: zip_path = {zip_path}")
print(f"DEBUG: mod_info = {mod_info}")

# Remove before committing!
```

### Python Debugger (pdb)
```python
import pdb

def problematic_function():
    # Code...
    pdb.set_trace()  # Execution stops here
    # More code...
```

**Debugger commands:**
- `n` - Next line
- `s` - Step into function
- `c` - Continue execution
- `p variable` - Print variable
- `l` - List code around current line
- `q` - Quit debugger

### VS Code Debugging
**Create .vscode/launch.json:**
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Monitor",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/fs25_mod_monitor.py",
            "console": "integratedTerminal"
        },
        {
            "name": "Python: Test FTP",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/test_connection.py",
            "console": "integratedTerminal"
        }
    ]
}
```

**Use breakpoints:**
1. Click left of line number to set breakpoint
2. Press F5 to start debugging
3. Use debug controls to step through code

## Common Development Tasks

### Adding a New Feature
**Example: Add Slack notifications**
```bash
# 1. Create branch
git checkout -b feature/slack-notifications

# 2. Add configuration option
# Edit config.example.py:
SLACK_WEBHOOK_URL = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

# 3. Implement feature
# Add to fs25_mod_monitor.py:
def send_slack_notification(changes):
    """Send notification to Slack."""
    # Implementation
    pass

# 4. Add test
# Create test_slack.py:
def test_slack_webhook():
    """Test Slack webhook."""
    # Implementation
    pass

# 5. Update documentation
# Edit wiki/Configuration-Options.md
# Edit README.md
# Edit CHANGELOG.md

# 6. Test
python run.py test
python test_slack.py

# 7. Commit
git add .
git commit -m "feat: Add Slack notification support"

# 8. Push and create PR
git push origin feature/slack-notifications
```

---

### Fixing a Bug
**Example: Fix parsing issue**
```bash
# 1. Create branch
git checkout -b fix/version-parsing

# 2. Write test that reproduces bug
# Add to test_mod_parser.py

# 3. Fix the bug
# Edit fs25_mod_monitor.py

# 4. Verify test now passes
python run.py test-mod test_mods/problem_mod.zip

# 5. Update CHANGELOG
# Edit CHANGELOG.md

# 6. Commit
git commit -m "fix: Parse version from <version> tag not descVersion"

# 7. Push and create PR
git push origin fix/version-parsing
```

### Updating Documentation
```bash
# 1. Create branch
git checkout -b docs/raspberry-pi-setup

# 2. Create/edit documentation
# Edit wiki/Raspberry-Pi-Setup.md

# 3. Preview changes locally
# (Use Markdown preview in IDE)

# 4. Commit
git commit -m "docs: Add Raspberry Pi setup guide"

# 5. Push and create PR
git push origin docs/raspberry-pi-setup
```

## Release Process

**For maintainers:**
### 1. Version Bump
**Update version in:**
- CHANGELOG.md (add new version section)
- Update any version references

### 2. Test Release
```bash
# Test everything still works
python run.py test
python run.py run

# Test on actual server
```

### 3. Create Release
```bash
# Tag the release
git tag -a v2.1.2 -m "Version 2.1.2"
git push origin v2.1.2

# Create GitHub release
# Go to GitHub → Releases → Draft new release
# Choose tag, add release notes from CHANGELOG
```

### 4. Announce
- Update README.md if needed
- Post in Discussions
- Notify contributors

## Getting Help

**Stuck on something?**

- 💬 Ask in [Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)
- 📧 Open issue with `question` label
- 📖 Check [Contributing Guide](Contributing-Guide)
- 👀 Look at existing PRs for examples

## Resources

### Documentation
- [Python Style Guide (PEP 8)](https://pep8.org/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Semantic Versioning](https://semver.org/)

### Tools
- [VS Code](https://code.visualstudio.com/)
- [PyCharm](https://www.jetbrains.com/pycharm/)
- [GitKraken](https://www.gitkraken.com/) (Git GUI)
- [Postman](https://www.postman.com/) (API testing)

**Ready to start developing?** See [Contributing Guide](Contributing-Guide) for contribution guidelines!
