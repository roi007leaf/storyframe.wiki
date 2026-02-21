# Frequently Asked Questions

## General Questions

### What is StoryFrame?

StoryFrame is a FoundryVTT module that enhances storytelling by synchronizing speaker portraits and coordinating skill checks between GMs and players. It provides a unified interface for narrative gameplay.

### What systems does StoryFrame support?

Currently:
- **D&D 5th Edition** (dnd5e)
- **Pathfinder 2nd Edition** (pf2e)

Other systems may be added based on demand.

### Is StoryFrame free?

Yes! StoryFrame is open source and completely free to use.

### Where can I get support?

- [Troubleshooting Guide](Troubleshooting)
- [GitHub Issues](https://github.com/roi007leaf/storyframe/issues)
- This Wiki

## Installation & Setup

### What are the requirements?

- FoundryVTT v13 or higher
- socketlib module (required dependency)
- D&D 5e or PF2e game system

### How do I install StoryFrame?

See the [Installation Guide](Installation) for detailed instructions.

Quickest method: Install from FoundryVTT module browser.

### Why won't StoryFrame enable?

Most common reason: **socketlib not enabled**.

Enable socketlib first, then enable StoryFrame.

### Do I need to configure anything after install?

No! StoryFrame works out of the box. Optional customization:
- Set keybinds for Speaker Wheel and journal parsing
- Customize quick skill buttons
- Create DC presets

## Using StoryFrame

### How do I open the GM Sidebar?

1. Open any journal entry
2. Click the StoryFrame toggle button in the journal header
3. Sidebar appears docked to the journal

### Can the GM Sidebar work without a journal?

Currently, no. The sidebar attaches to journals. Keep a journal open while using StoryFrame.

Standalone mode is planned for future versions.

### How do players access StoryFrame?

Players have two interfaces:
- **Player Viewer**: Shows active speakers (auto-opens when GM sends content)
- **Player Sidebar**: Shows pending rolls and challenges

Access via StoryFrame button in token controls toolbar.

### Do players need to manually open the viewer?

No! The Player Viewer automatically opens when the GM sends:
- Speakers
- Skill check requests
- Challenges

Players can also manually open it anytime.

## Speaker Management

### How do I add speakers?

Four methods:
1. Drag actors from Actors sidebar
2. Click actors in "Journal Actors" section
3. Click images in "Journal Images" section
4. Click "Add NPC" and enter name/image manually

See [Speaker Management](Speaker-Management) for details.

### Can I add non-actor speakers?

Yes! Use the "Add NPC" button and provide:
- Name (required)
- Image path or URL (optional)

Perfect for improvised NPCs without creating actors.

### How many speakers can I have at once?

No hard limit, but 3-6 speakers is ideal for UI clarity. More than 10 may feel crowded.

### Do speakers persist between sessions?

Speakers are stored in scene flags, so:
- Same scene: Speakers persist
- Different scene: Need to re-add
- Solution: Use Scene Editor to save speaker groups

### What is the Speaker Wheel?

A radial quick-selection menu. Hold a keybind and move mouse to rapidly switch active speakers. If you have saved speaker scenes, the wheel shows a scene list first — select a scene to drill into its speakers. You can also edit a speaker's name directly from the wheel.

Perfect for fast-paced dialogue. See [Speaker Wheel](Speaker-Wheel).

### Can I hide a speaker's name from players?

Yes. Hover over a speaker portrait in the GM Sidebar and click the eye/name toggle button. The speaker's portrait will still be shown to players, but their name will be hidden. Click again to restore the name.

## Skill Checks

### How do I request a skill check?

1. Add PCs to participant list
2. Select which PCs should roll (checkboxes)
3. Set a DC
4. Click a skill button

Players receive roll requests immediately.

### What are secret rolls?

Secret rolls let players roll normally but only the GM sees if they succeeded. Perfect for:
- Perception (spotting hidden things)
- Insight (detecting lies)
- Stealth (enemy detection)

Enable via "Secret" checkbox before requesting.

### What is "Allow Only One"?

The "Allow Only One" toggle makes it so only the first player to complete a roll for a given request has that roll count. Subsequent rolls from others in the same batch are ignored. Useful for competitive checks or when you only want the fastest response.

Enable via the lock/toggle button next to the DC field before requesting.

### Can I reorder skill buttons?

Yes! Drag skill buttons within a category to reorder them. You can also drag category headers to reorder entire categories. The order saves automatically per world and persists across sessions.

### Can I request multiple checks at once?

Yes! Select participants, set DC, then click multiple skill buttons. All requests sent together.

### How do I cancel a roll request?

In the "Rolls" tab:
- Click X on individual requests to cancel one
- Click "Cancel All" to clear all pending

### What if a player doesn't have the requested skill?

StoryFrame warns you (skill shown in red/grey) and skips that player. Other selected players still receive the request.

## Challenge System

### What is a challenge?

A multi-option skill challenge where players choose their approach. Each option has different skill requirements.

Example: "Infiltrate the Castle" with options to climb, sneak, or bluff past guards.

### How do I create challenges?

Two methods:
1. **Manual**: Click "Present Challenge" and use the Challenge Builder
2. **From Text**: Select journal text with skill checks and use the keybind to auto-create

See [Challenge System](Challenge-System).

### Can I save challenges for reuse?

Yes! Check "Save to library" when creating. Access saved challenges from the "Challenges" button.

### What are locked options?

In PF2e, options can require minimum proficiency (Trained, Expert, etc.). Players without required training see those options as locked.

Encourages character specialization.

### Can players roll for multiple options?

Yes, unless the GM narrates otherwise. Usually players choose one approach and commit to it narratively.

## Scenes

### What is a "scene" in StoryFrame?

A saved group of speakers you can quickly load. Not the same as a Foundry scene.

Example: "Tavern NPCs" - saves the bartender, regulars, and guards for quick loading.

### How do I save speakers as a scene?

1. Add speakers to GM Sidebar
2. Click "Save Speakers as Scene" button (bookmark icon)
3. Enter scene name
4. Click "Create Scene"

### How do I load a saved scene?

From the "Saved Scenes" list in GM Sidebar, click the scene name. All speakers load instantly.

See [Scene Editor](Scene-Editor).

## System-Specific

### (D&D 5e) Do ability saves work?

Yes! Request "Strength Save", "Wisdom Save", etc. like any skill check.

### (D&D 5e) What about advantage/disadvantage?

Set the base DC in StoryFrame. Players apply advantage/disadvantage via their roll dialog.

### (D&D 5e) Are tool proficiencies supported?

Not directly. Request ability checks and players manually apply tool proficiency if applicable.

### (PF2e) How do proficiency requirements work?

In challenges, set minimum proficiency per skill. Players without that training see locked options.

Basic skill checks don't enforce proficiency (system handles it).

### (PF2e) Can I use lore skills?

Yes! In Challenge Builder, type lore name (e.g., "Academia Lore"). Players with that lore can use it.

### (PF2e) What about skill actions?

Many skills show action options (e.g., Deception: Lie, Feint). Select specific action or generic skill use.

## Technical

### Why does StoryFrame require socketlib?

socketlib provides reliable real-time communication between GM and players. It handles:
- Speaker synchronization
- Roll request delivery
- Challenge presentation

Without it, StoryFrame can't function.

### Does StoryFrame work on Forge/other hosting?

Yes! StoryFrame works on any FoundryVTT hosting:
- The Forge
- Foundry Server (self-hosted)
- Other hosting services

Requires FoundryVTT v13+ and socketlib.

### Will StoryFrame slow down my game?

No. StoryFrame is lightweight:
- Minimal performance impact
- Efficient socket usage
- Images cached after first load

If experiencing lag, check total module count and general Foundry performance.

### Can I use StoryFrame with other dialogue modules?

Possibly, but not recommended. StoryFrame may conflict with:
- Theatre Inserts
- ConversationHUD
- Other speaker/dialogue modules

Test in a separate world first.

### Does StoryFrame collect any data?

No. StoryFrame:
- Runs entirely locally
- No external connections
- No telemetry or analytics
- All data stored in your world

## Feature Requests

### Can you add support for [system]?

Maybe! System support depends on:
- System's skill/check structure
- Community demand
- Development time

Submit requests on [GitHub Issues](https://github.com/roi007leaf/storyframe/issues).

### Will you add [feature]?

Check the [GitHub Issues](https://github.com/roi007leaf/storyframe/issues) for:
- Planned features
- Feature requests
- Roadmap

Submit new ideas there with:
- Clear description
- Use case
- Why it's valuable

### Can I contribute to StoryFrame?

Yes! StoryFrame is open source. See the [GitHub repository](https://github.com/roi007leaf/storyframe) for:
- Contribution guidelines
- Development setup
- Open issues

## Troubleshooting

### Something isn't working, what should I do?

1. Check [Troubleshooting Guide](Troubleshooting)
2. Verify socketlib is enabled
3. Check console (F12) for errors
4. Try with only StoryFrame and socketlib enabled
5. Report issue on GitHub if problem persists

### How do I report a bug?

1. Go to [GitHub Issues](https://github.com/roi007leaf/storyframe/issues)
2. Search existing issues first
3. Click "New Issue"
4. Provide:
   - FoundryVTT version
   - StoryFrame version
   - Game system
   - Console errors
   - Steps to reproduce

### Where can I find more help?

- [Quick Start Guide](Quick-Start-Guide) - Getting started
- [GM Guide](GM-Guide) - Complete GM documentation
- [Player Guide](Player-Guide) - Player documentation
- [Troubleshooting](Troubleshooting) - Common issues
- [GitHub Issues](https://github.com/roi007leaf/storyframe/issues) - Bug reports and feature requests

## Best Practices

### What's the best workflow for using StoryFrame?

**Preparation:**
1. Create saved scenes for recurring NPCs
2. Set up DC presets for common difficulties
3. Save challenge templates

**During Session:**
1. Load speaker scene or add speakers on the fly
2. Use Speaker Wheel for rapid dialogue switching
3. Request skill checks as needed
4. Present challenges for key decisions

**Clean Up:**
- Clear speakers when scene ends
- Cancel old roll requests
- Clear completed challenges

### How can I make the most of StoryFrame?

- **Pre-plan**: Save scenes and challenges during prep
- **Practice**: Use Speaker Wheel to build muscle memory
- **Customize**: Set up DC presets and quick skills for your game
- **Integrate**: Parse checks from journal text you've already written

### Any tips for new users?

1. Start simple - just speakers and basic checks
2. Learn Speaker Wheel keybind - huge time saver
3. Use DC presets for consistency
4. Save scenes as you go, not all at once
5. Share Player Guide with your players

## Version & Updates

### What version am I using?

Check module.json in the StoryFrame module folder, or:
1. Game Settings > Manage Modules
2. Find StoryFrame
3. Version shown in description

Current version: **1.8.3**

### How do I update StoryFrame?

1. Game Settings > Manage Modules
2. Click "Update All" or update StoryFrame specifically
3. Restart world

Or reinstall from module browser.

### Where are the release notes?

Check the [GitHub Releases](https://github.com/roi007leaf/storyframe/releases) page for:
- Version history
- Feature additions
- Bug fixes
- Breaking changes

---

**Still have questions?** Ask on [GitHub Issues](https://github.com/roi007leaf/storyframe/issues)!
