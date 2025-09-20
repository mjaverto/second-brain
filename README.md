# Second Brain System

A template for building your personal second brain using the PARA Method - a simple, proven system for organizing all your digital information.

## 🚀 Quick Start

1. **Setup your profile**: Copy `.cursor/rules/me.mdc.sample` to `me.mdc` and fill in your details
2. **Start organizing**: Add your projects, areas, resources, and archives
3. **Let AI help**: Cursor will automatically organize content using PARA rules

## 📂 The PARA Method

PARA is a universal system for organizing digital information created by Tiago Forte. It stands for:

- **Projects** - Things you're actively working on with a deadline
- **Areas** - Ongoing responsibilities to maintain
- **Resources** - Topics of interest for future reference  
- **Archives** - Inactive items from the other categories

The key principle: **Organize by actionability, not by subject**. Instead of folders like "Marketing" or "Design", organize by what you're actively doing.

👉 **[Learn more about PARA](https://fortelabs.com/blog/para/)** - Read Tiago Forte's comprehensive guide

## 🤖 Cursor Rules

The `.cursor/rules/` folder contains configuration for AI assistants:

**Shareable Rules** (committed to git):
- `para.mdc` - PARA organization principles that ensure content goes in the right folder
- `me.mdc.sample` - Template for personal information

**Personal Rules** (gitignored):
- `me.mdc` - Your personal profile and preferences
- `personal/` - Private rules and configurations that stay on your machine

This separation lets you share the template publicly while keeping your personal information private.

## 📝 Best Practices

### Weekly Review
- Archive completed projects
- Update active project status
- Clean up resources

### File Naming
- Use dates: `2024-01-15-meeting-notes.md`
- Be descriptive: `website-redesign-mockups.fig`
- Stay consistent

### Keep It Simple
- Don't over-categorize
- When in doubt, put it in Resources
- Focus on actionability, not perfection

## 🔌 Suggested MCP Servers

Enhance your second brain with Model Context Protocol servers:

### 📧 [Google Workspace MCP](https://github.com/taylorwilsdon/google_workspace_mcp)
Control Gmail, Calendar, Drive, Docs, Tasks, and more. Perfect for integrating your Google ecosystem with PARA.

### 🍎 [Apple MCP](https://github.com/supermemoryai/apple-mcp)
Native macOS integration for Apple users. Control system functions and Apple apps from your second brain.

### Integration Example
- Pull important emails → `PARA/1-Projects/[project]/communications/`
- Sync calendar events → Track project deadlines
- Archive completed docs → `PARA/4-Archives/Completed-Projects/`

## 📚 Resources

- [The PARA Method](https://fortelabs.com/blog/para/) - Original article by Tiago Forte
- [Building a Second Brain](https://www.buildingasecondbrain.com/) - Complete methodology
- [SETUP.md](SETUP.md) - Detailed setup instructions

---

*The goal is not perfect organization, but having a system that helps you get things done!*