# Cursor Rules Configuration

This directory contains configuration files for Cursor AI to understand and work effectively with your second brain.

## Files

### me.mdc.sample
A template for personal information that helps AI assistants provide personalized assistance. Copy this to `me.mdc` and fill in your details.

**Note**: `me.mdc` is gitignored to protect your privacy.

### para.mdc
The core rules for the PARA Method implementation. This file should always be included in AI contexts to ensure proper organization of generated content.

### personal/ (gitignored)
A directory for any additional personal rules or configurations you don't want to share publicly.

## Setup Instructions

1. Copy the sample file:
   ```bash
   cp me.mdc.sample me.mdc
   ```

2. Edit `me.mdc` with your personal information

3. The `para.mdc` file is already configured and ready to use

## How Cursor Uses These Files

Cursor automatically discovers and loads `.mdc` files from this directory. They provide context to the AI about:
- Your personal preferences and background
- The PARA organizational system
- How to properly organize generated content
- Project-specific guidelines

## Best Practices

- Keep `me.mdc` updated with current information
- Review `para.mdc` periodically to ensure it matches your workflow
- Add project-specific rules as needed
- Use the `personal/` directory for sensitive configurations

---

*Remember: Never commit personal information to public repositories!*
