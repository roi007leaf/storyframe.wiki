# Installation

## Requirements

- **FoundryVTT**: Version 13 or higher
- **Required Module**: [socketlib](https://foundryvtt.com/packages/socketlib)
- **Supported Systems**: D&D 5e or Pathfinder 2e

## Install from FoundryVTT

### Method 1: Install from Module Browser (Recommended)

1. Launch FoundryVTT and navigate to **Game Worlds**
2. Click **Add-on Modules**
3. Click **Install Module**
4. Search for "**StoryFrame**" in the module browser
5. Click **Install**
6. Enable the module in your game world settings

### Method 2: Install via Manifest URL

1. Launch FoundryVTT and navigate to **Game Worlds**
2. Click **Add-on Modules**
3. Click **Install Module**
4. Paste the manifest URL in the field at the bottom
5. Click **Install**

## Installing socketlib

StoryFrame requires the **socketlib** module to function. If you don't have it installed:

1. Open the module browser in FoundryVTT
2. Search for "**socketlib**"
3. Click **Install**

socketlib will be automatically installed as a dependency when you install StoryFrame from the module browser.

## Enabling StoryFrame

After installation:

1. Navigate to your **Game World**
2. Click **Edit World**
3. Go to the **Modules** tab
4. Find "**Storyframe**" in the list
5. Check the box to enable it
6. Make sure "**socketlib**" is also enabled
7. Click **Save Configuration**
8. Launch your world

## Verification

To verify StoryFrame is installed correctly:

### For Game Masters

1. Open any journal entry
2. You should see a StoryFrame button/icon in the journal header
3. Open the StoryFrame GM Sidebar - it should appear as a dockable panel

### For Players

1. Look for the StoryFrame button in the token controls toolbar
2. Click it to open the Player Viewer (it will be empty until the GM sends content)

## Next Steps

- [Quick Start Guide](Quick-Start-Guide) - Learn the basics
- [GM Guide](GM-Guide) - Complete GM documentation
- [Player Guide](Player-Guide) - Guide for players

## Troubleshooting Installation

### Module Not Appearing

- Ensure you're running FoundryVTT v13 or higher
- Check that socketlib is installed and enabled
- Refresh your modules list
- Try restarting FoundryVTT

### Module Won't Enable

- Check the console (F12) for error messages
- Ensure socketlib is enabled first
- Verify you're using a supported game system (dnd5e or pf2e)

### Need Help?

- Check the [Troubleshooting](Troubleshooting) page
- Review the [FAQ](FAQ)
- Report issues on [GitHub](https://github.com/roi007leaf/storyframe/issues)
