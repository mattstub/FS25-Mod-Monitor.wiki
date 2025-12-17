# Contributing Guide
Thank you for considering contributing to the FS25 Mod Monitor! This guide will help you get started.

## Ways to Contribute
You don't need to be a developer to contribute! Here are ways you can help:

### 🐛 Report Bugs
Found a bug? [Open an issue](https://github.com/mattstub/FS25-Mod-Monitor/issues/new) with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Your platform (Windows/Mac/Linux)
- Python version
- Output of `python run.py test`

### 💡 Suggest Features
Have an idea? [Open a feature request](https://github.com/mattstub/FS25-Mod-Monitor/issues/new) with:
- What feature you want
- Why it would be useful
- How you envision it working
- Any alternatives you've considered

### 📝 Improve Documentation
Help others by:
- Fixing typos or unclear explanations
- Adding examples
- Writing tutorials
- Translating to other languages
- Updating outdated information

### 💬 Help Others
Support the community:
- Answer questions in [Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)
- Help troubleshoot issues
- Share your setup/configuration
- Write blog posts or guides

### 💻 Contribute Code
Submit bug fixes or features:
- Fix known bugs
- Add requested features
- Improve performance
- Add tests
- Refactor code

## Getting Started

### 1. Fork the Repository
Click the "Fork" button on [GitHub](https://github.com/mattstub/FS25-Mod-Monitor)

### 2. Clone Your Fork
```bash
git clone https://github.com/YOUR-USERNAME/FS25-Mod-Monitor.git
cd FS25-Mod-Monitor
```

### 3. Set Up Development Environment
```bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create config for testing
cp config.example.py config.py
# Edit config.py with test server credentials
```

### 4. Create a Branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

**Branch naming conventions:**
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation only
- `refactor/` - Code refactoring
- `test/` - Adding tests

## Making Changes

### Code Style
**Python:**
- Follow [PEP 8](https://pep8.org/) style guide
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Use descriptive variable names

**Example:**
```python
# Good
def extract_mod_info(zip_path, file_size):
    """Extract metadata from mod zip file."""
    with zipfile.ZipFile(zip_path, 'r') as zip_ref:
        # Implementation
        pass

# Avoid
def extract(z, s):
    # No docstring, unclear parameter names
    pass
```

### Documentation
**Docstrings for functions:**
```python
def parse_moddesc(xml_content):
    """
    Parse modDesc.xml content and extract metadata.
    
    Args:
        xml_content: String containing XML content
        
    Returns:
        dict: Metadata containing title, version, author
        
    Raises:
        ET.ParseError: If XML is malformed
    """
    # Implementation
```

**Comments:**
```python
# Good: Explain WHY, not WHAT
# Use FTP instead of SFTP because G-Portal doesn't support SSH keys
client = ftplib.FTP()

# Avoid: States the obvious
# Connect to FTP
client.connect(host, port)
```

### Testing Your Changes
**Run existing tests:**
```bash
python run.py test
```

**Test manually:**
```bash
# Test FTP connection
python run.py test-ftp

# Test Discord webhook
python run.py test-discord

# Test mod parsing
python run.py test-mod test_mods/sample_mod.zip

# Run the monitor
python run.py run
```

**Test on your actual server:**
1. Configure config.py with real credentials
2. Run monitor manually
3. Make a mod change
4. Run again and verify Discord notification

### Commit Messages
**Format:**
```
<type>: <short summary>

<detailed description>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation only
- `style:` - Code style (formatting, no logic change)
- `refactor:` - Code restructuring (no feature change)
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

**Examples:**

**Good:**
```
feat: Add support for FTPS (explicit TLS)

- Add auto-detection for FTPS vs FTP
- Try FTPS first, fallback to plain FTP
- Update connection test to show protocol used

Closes #42
```

**Good:**
```
fix: Version parser reading descVersion instead of version tag

Previously extract_mod_info() was using root.get('descVersion')
which returns the XML schema version (98), not the mod version.

Changed to root.find('version').text to read the correct element.

Fixes #123
```

**Avoid:**
```
fixed stuff
```

```
made changes
```

---

## Submitting Changes

### 1. Push to Your Fork
```bash
git push origin feature/your-feature-name
```

### 2. Create Pull Request
1. Go to your fork on GitHub
2. Click "Pull Request"
3. Select your branch
4. Fill out the PR template:
   - **Title:** Clear summary of changes
   - **Description:** What and why
   - **Testing:** How you tested
   - **Screenshots:** If UI changes

**Example PR description:**
```markdown
## Changes
Added support for FTPS (FTP over explicit TLS) to improve security.

## Motivation
Some servers require encrypted FTP connections. Plain FTP sends 
credentials in cleartext.

## Implementation
- Added ftplib.FTP_TLS support
- Auto-detection: tries FTPS first, falls back to FTP
- Connection test shows which protocol is used

## Testing
- [x] Tested with FTPS server (successful)
- [x] Tested with plain FTP server (fallback works)
- [x] Ran test suite (all pass)
- [x] Tested Discord notifications

## Screenshots
```
[Include terminal output showing connection type]
```
```

### 3. Code Review
**What to expect:**
- Maintainers will review your code
- May request changes
- Discussion about implementation
- Suggestions for improvement

**How to respond:**
- Be open to feedback
- Ask questions if unclear
- Make requested changes
- Push updates to same branch (PR auto-updates)

### 4. Merging
Once approved:
- Maintainer will merge your PR
- Your changes will be in the next release
- You'll be added to contributors list!

## Development Workflow

### Typical Workflow
```bash
# 1. Update your fork
git checkout main
git pull upstream main
git push origin main

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Make changes
# Edit files...

# 4. Test changes
python run.py test

# 5. Commit
git add .
git commit -m "feat: Add my feature"

# 6. Push
git push origin feature/my-feature

# 7. Create PR on GitHub

# 8. After PR is merged, update main
git checkout main
git pull upstream main
git push origin main

# 9. Delete feature branch
git branch -d feature/my-feature
git push origin --delete feature/my-feature
```

### Keeping Your Fork Updated
**Add upstream remote (one time):**
```bash
git remote add upstream https://github.com/mattstub/FS25-Mod-Monitor.git
```

**Sync with upstream:**
```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

## Issue Guidelines

### Before Creating an Issue
**Search first:**
- Check [existing issues](https://github.com/mattstub/FS25-Mod-Monitor/issues)
- Check [closed issues](https://github.com/mattstub/FS25-Mod-Monitor/issues?q=is%3Aissue+is%3Aclosed)
- Search [Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)

### Bug Report Template
```markdown
## Description
Brief description of the bug

## Steps to Reproduce
1. Run command X
2. Do action Y
3. See error Z

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [Windows 10 / macOS 12 / Ubuntu 22.04]
- Python version: [output of `python --version`]
- Monitor version: [output of `git describe --tags`]

## Output
```
[Paste output of `python run.py test`]
[Paste error messages]
```

## Additional Context
Any other relevant information
```

### Feature Request Template
```markdown
## Feature Description
Clear description of the feature

## Use Case
Why is this feature needed? What problem does it solve?

## Proposed Solution
How you envision this working

## Alternatives Considered
Other approaches you've thought about

## Additional Context
Any other relevant information
```

## Code Contribution Guidelines

### What to Contribute
**Good first issues:**
- Documentation improvements
- Adding tests
- Fixing typos
- Small bug fixes
- Adding examples

**More advanced:**
- New features from issues
- Performance improvements
- Refactoring
- Adding protocols (email, Slack, etc.)

### What NOT to Contribute
**Avoid:**
- Massive refactors without discussion first
- Breaking changes without migration path
- Features not requested/discussed
- Changes that only work on one platform
- Removing features without discussion

**Always discuss large changes first!**

## Testing Guidelines

### Manual Testing
**Required before PR:**
1. ✅ Connection test passes: `python run.py test-ftp`
2. ✅ Discord test passes: `python run.py test-discord`
3. ✅ All tests pass: `python run.py test`
4. ✅ Monitor runs without errors: `python run.py run`
5. ✅ Tested on actual server (not just mock)

### Test Coverage
**When adding features:**
- Add test cases if possible
- Test edge cases
- Test error handling
- Document test cases in PR

**Example test cases to consider:**
- Empty mods folder
- Corrupted zip files
- Missing modDesc.xml
- Invalid credentials
- Network timeouts
- Large mod files
- Special characters in filenames

## Documentation Guidelines

### What to Document
**Always document:**
- New features
- Changed behavior
- New configuration options
- Breaking changes
- Migration steps

**Where to document:**
- Code: Docstrings and comments
- README.md: Quick start and overview
- Wiki: Detailed guides
- CHANGELOG.md: Version history

### Documentation Style
**Be clear and concise:**
```markdown
<!-- Good -->
## Configuration

Edit `config.py` with your server details:

```python
SFTP_HOST = "your.server.com"
SFTP_PORT = 21
```

<!-- Avoid -->
## Configuration

You need to configure the application by editing the configuration 
file which is called config.py and it needs to have your server details
in it so the monitor knows where to connect...
```

**Use examples:**
```markdown
<!-- Good -->
Version format: `Major.Minor.Patch.Build`

Examples:
- `1.0.0.0` - Initial release
- `1.1.0.0` - New feature
- `1.1.1.0` - Bug fix

<!-- Less helpful -->
Use semantic versioning.
```

## Security

### Reporting Security Issues
**Do NOT open public issues for security vulnerabilities.**
**Instead:**
1. Email: [Create private security advisory on GitHub]
2. Include:
   - Description of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

We'll respond ASAP and work on a fix before public disclosure.

### Security Considerations
**When contributing:**
- Never commit credentials
- Don't log sensitive data
- Validate all user input
- Use secure connections (FTPS/SFTP over FTP)
- Follow secure coding practices

## Code of Conduct

### Our Pledge
We pledge to make participation a harassment-free experience for everyone.

### Standards
**Examples of acceptable behavior:**
- ✅ Being respectful
- ✅ Accepting constructive criticism
- ✅ Focusing on what's best for community
- ✅ Showing empathy

**Examples of unacceptable behavior:**
- ❌ Harassment or discriminatory comments
- ❌ Trolling or insulting comments
- ❌ Public or private harassment
- ❌ Publishing others' private information

### Enforcement
Instances of unacceptable behavior may be reported to project maintainers. 
All complaints will be reviewed and investigated.

## Recognition

### Contributors
All contributors are recognized in:
- GitHub contributors list
- CHANGELOG.md (for significant contributions)
- README.md (major contributors)

### Types of Contributions Recognized
- 💻 Code
- 📝 Documentation
- 🐛 Bug reports
- 💡 Ideas
- ❓ Answering questions
- 🌍 Translation
- 👀 Code review

## Questions?
**Need help contributing?**
- 💬 Ask in [Discussions](https://github.com/mattstub/FS25-Mod-Monitor/discussions)
- 📧 Open an issue with question
- 📖 Check [Development Workflow](Development-Workflow)

**Not sure where to start?**
- Look for issues labeled `good first issue`
- Look for issues labeled `help wanted`
- Ask in Discussions what help is needed

## Thank You!
Every contribution, no matter how small, makes this project better. 
Thank you for being part of the FS25 Mod Monitor community! 🚜✨

**Ready to contribute?** See [Development Workflow](Development-Workflow) for detailed technical setup.
