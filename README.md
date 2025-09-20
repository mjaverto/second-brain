# Second Brain System

Welcome to your organized second brain! This system uses the PARA Method to help you manage all your digital information effectively.

## 🗂️ Directory Structure

```
second-brain/
├── PARA/                      # Main organization system
│   ├── 1-Projects/           # Active projects with deadlines
│   ├── 2-Areas/              # Ongoing responsibilities
│   ├── 3-Resources/          # Reference materials
│   └── 4-Archives/           # Completed/inactive items
├── Scripts/                   # Utility and automation scripts
│   ├── automation/
│   ├── utilities/
│   └── data-processing/
├── .cursor/                   # Cursor AI configuration
│   └── rules/                # AI assistant rules
│       ├── me.mdc           # Personal information template
│       └── para.mdc         # PARA method guidelines
└── README.md                  # This file
```

## 🚀 Quick Start

1. **Fill out your personal information**:
   - Edit `.cursor/rules/me.mdc` with your details
   - This helps AI assistants provide personalized help

2. **Start capturing**:
   - New tasks/ideas → Projects or Areas
   - Reference material → Resources
   - Completed work → Archives

3. **Use the decision framework**:
   - Is it actionable with a deadline? → **Projects**
   - Is it an ongoing responsibility? → **Areas**
   - Is it reference material? → **Resources**
   - Is it completed/inactive? → **Archives**

## 📋 PARA Categories Explained

### 1️⃣ Projects
Current initiatives with specific outcomes:
- Website Redesign
- Learn Spanish
- Quarterly Report
- New Product Launch

### 2️⃣ Areas
Ongoing responsibilities to maintain:
- Health
- Finances
- Career
- Family
- Personal Development

### 3️⃣ Resources
Topics of interest for future reference:
- Productivity tips
- Industry research
- Book notes
- Templates

### 4️⃣ Archives
Inactive items from other categories:
- Completed projects
- Past responsibilities
- Outdated resources

## 🔧 Scripts Folder

Store your automation and utility scripts here:
- `automation/` - Workflow automation scripts
- `utilities/` - Helper scripts for maintenance
- `data-processing/` - Data transformation scripts

## 🤖 Cursor Rules

The `.cursor/rules/` folder contains:
- **me.mdc**: Your personal profile for AI context
- **para.mdc**: PARA implementation rules (always include this)

## 📝 Best Practices

1. **Weekly Reviews**:
   - Archive completed projects
   - Update active project status
   - Clean up resources

2. **File Naming**:
   - Use dates: `2024-01-15-meeting-notes.md`
   - Be descriptive: `website-redesign-mockups.fig`
   - Stay consistent

3. **Keep it Simple**:
   - Don't over-categorize
   - When in doubt, put it in Resources
   - Focus on actionability, not perfection

## 🎯 Key Principle

**Organize by actionability, not by subject!**

Instead of creating folders like "Marketing" or "Design", organize by:
- What you're actively working on (Projects)
- What you need to maintain (Areas)
- What might be useful (Resources)

## 🔄 Maintenance Schedule

- **Daily**: Add new items to appropriate PARA folder
- **Weekly**: Review projects, archive completed items
- **Monthly**: Clean up Resources, reorganize if needed
- **Quarterly**: Major cleanup and restructuring

## 📚 Additional Resources

- [The PARA Method](https://fortelabs.com/blog/para/) - Original article by Tiago Forte
- [Building a Second Brain](https://www.buildingasecondbrain.com/) - Complete methodology

## 🔌 Suggested MCP Servers

Enhance your second brain with these Model Context Protocol (MCP) servers that integrate with AI assistants:

### 📧 Google Workspace MCP
**Repository**: [google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp)

Control your entire Google Workspace from your second brain:
- **Gmail**: Send, search, and manage emails
- **Google Calendar**: Create events, check availability, manage schedules
- **Google Drive**: Upload, organize, and search files
- **Google Docs/Sheets/Slides**: Create and edit documents
- **Google Tasks**: Manage todo lists and tasks
- **Google Forms**: Create surveys and collect responses
- **Google Chat**: Send messages and collaborate

Perfect for integrating your second brain with your existing Google ecosystem. Automatically organize emails into PARA folders, sync calendar events with projects, and maintain resources in Google Drive.

### 🍎 Apple MCP
**Repository**: [apple-mcp](https://github.com/supermemoryai/apple-mcp)

Native Apple ecosystem integration for Mac users:
- **macOS Integration**: System-level controls and automation
- **Apple Apps**: Integrate with native Apple applications
- **Shortcuts**: Trigger Apple Shortcuts from your second brain
- **System Information**: Access device and system data

Ideal for Mac users who want to connect their second brain with Apple's ecosystem, enabling seamless workflow automation and system integration.

### 🚀 How to Use MCP Servers

1. **Install in Cursor/Claude Desktop**: Add the MCP server configuration to your AI assistant settings
2. **Connect to Second Brain**: Configure the servers to work within your PARA structure
3. **Automate Workflows**: Create scripts in the Scripts folder that leverage MCP capabilities
4. **Maintain Organization**: Ensure all data pulled from these services goes into appropriate PARA folders

Example workflow:
- Use Google Workspace MCP to pull important emails into `PARA/1-Projects/[project-name]/communications/`
- Sync Google Calendar events to track project deadlines
- Archive completed Google Docs to `PARA/4-Archives/Completed-Projects/`

---

*Remember: The goal is not perfect organization, but having a system that helps you get things done!*
