# Second Brain Setup Guide

This guide will help you set up your personal second brain system using the PARA Method.

## 🚀 Quick Start

### 1. Clone or Fork This Repository

```bash
# Clone the template
git clone https://github.com/yourusername/second-brain.git my-second-brain
cd my-second-brain

# Remove the template's git history and start fresh
rm -rf .git
git init
```

### 2. Configure Your Personal Information

```bash
# Copy the template to create your personal configuration
cp .cursor/rules/me.mdc.sample .cursor/rules/me.mdc

# Edit with your information
# This file is gitignored and won't be committed
nano .cursor/rules/me.mdc  # or use your preferred editor
```

### 3. Start Using Your Second Brain

- **Create your first project** in `PARA/1-Projects/`
- **Set up your areas** in `PARA/2-Areas/`
- **Collect resources** in `PARA/3-Resources/`
- **Archive completed work** in `PARA/4-Archives/`

## 📁 What Gets Committed vs What Stays Private

### ✅ Committed to Git (Public)
- README files in each PARA folder (examples and guidelines)
- Scripts folder README files
- `.cursor/rules/para.mdc` (PARA method rules)
- `.cursor/rules/me.mdc.sample` (template for others)
- This setup guide

### 🔒 Git Ignored (Private)
- All actual content in PARA folders
- Your personal `me.mdc` file
- Any scripts you create
- Personal notes and projects
- The `personal/` folder in `.cursor/rules/`

## 🔧 Customization

### Adding Your Own Projects

1. Create a project folder with date prefix:
```bash
mkdir PARA/1-Projects/2024-03-My-Project
```

2. Add your project files - they'll be automatically gitignored

### Creating Custom Scripts

1. Add scripts to appropriate folders:
```bash
# Automation script
touch Scripts/automation/my-automation.py

# Utility script  
touch Scripts/utilities/project-report.sh

# Data processing
touch Scripts/data-processing/analyze-notes.py
```

2. Your scripts are gitignored by default

### Personal Cursor Rules

Add personal rules that you don't want to share:
```bash
mkdir -p .cursor/rules/personal
echo "My private rules" > .cursor/rules/personal/private.mdc
```

## 🔄 Syncing Your Second Brain

### Option 1: Private GitHub Repository
Keep everything including your personal data:

```bash
# Create a private repo on GitHub first, then:
git add .
git commit -m "Initial second brain setup"
git remote add origin git@github.com:yourusername/my-second-brain-private.git
git push -u origin main
```

### Option 2: Cloud Storage
Use Dropbox, Google Drive, or iCloud for the entire folder.

### Option 3: Hybrid Approach
- Public repo for structure and templates
- Cloud storage or private repo for actual content

## 🤖 AI Integration

### With Cursor

The `.cursor/rules/` folder is automatically discovered by Cursor. Your AI assistant will:
- Understand your personal context from `me.mdc`
- Follow PARA organization rules from `para.mdc`
- Organize all generated content properly

### With MCP Servers

Install suggested MCP servers for enhanced functionality:
- Google Workspace MCP for Gmail, Calendar, Drive integration
- Apple MCP for macOS system integration

## 📚 Resources

- [PARA Method](https://fortelabs.com/blog/para/) - Original methodology
- [Building a Second Brain](https://www.buildingasecondbrain.com/) - Complete system
- [MCP Servers](https://github.com/topics/mcp-server) - Available integrations

## ❓ FAQ

### Q: Can I modify the PARA structure?
A: Yes! The structure is a starting point. Adapt it to your needs while keeping the core principle of organizing by actionability.

### Q: How do I handle sensitive information?
A: Keep sensitive data in the PARA folders (which are gitignored) or use the `.cursor/rules/personal/` directory for sensitive rules.

### Q: Can I share some projects publicly?
A: Yes! You can modify `.gitignore` to selectively include specific projects or create a separate public projects folder.

### Q: How often should I archive?
A: Weekly reviews for projects, monthly for areas, quarterly for major cleanup.

---

*Happy building your second brain! 🧠*
