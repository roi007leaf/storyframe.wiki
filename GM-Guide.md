# GM Guide

Complete guide for Game Masters using StoryFrame.

## Table of Contents

- [Overview](#overview)
- [GM Sidebar](#gm-sidebar)
- [Speaker Management](#speaker-management)
- [Participant Management](#participant-management)
- [Skill Checks](#skill-checks)
- [Challenge System](#challenge-system)
- [Scene Management](#scene-management)
- [Speaker Wheel](#speaker-wheel)
- [Advanced Features](#advanced-features)

## Overview

StoryFrame provides GMs with comprehensive tools for managing narrative flow and coordinating skill checks. The main interface is the **GM Sidebar**, which appears alongside journal entries.

## GM Sidebar

### Opening the GM Sidebar

- **From Journal**: Open any journal and click the StoryFrame toggle button
- **Keybind**: Configure a keybind in FoundryVTT settings (Module Keybindings)
- **Auto-Open**: Enable in module settings to open automatically with journals

### Sidebar Layout

The GM Sidebar contains three main tabs:

1. **NPCs Tab** - Manage speaker portraits and active speaker
2. **PCs Tab** - Manage participants, request skill checks, and monitor pending rolls
3. **Challenges Tab** - View and manage active challenges

### Docking & Positioning

- The sidebar can be dragged and repositioned
- Minimize with the minimize button
- Close with the X button (opens again when toggling from journal)

## Speaker Management

### Adding Speakers

**Method 1: Drag & Drop**
- Drag any actor from the Actors sidebar
- Drop onto the GM Sidebar NPC section
- Actor portrait and name are added automatically

**Method 2: From Journal**
- Open a journal with actor links
- Look in the "Journal Actors" section
- Click any actor to add as speaker

**Method 3: Manual Entry**
- Click the "Add NPC" button (+)
- Enter a speaker name
- Optionally provide an image path

**Method 4: From Images**
- If journal has images, they appear in "Journal Images"
- Click an image to add as speaker

### Selecting Active Speaker

- Click any NPC portrait to set as active speaker
- Active speaker is highlighted with a border/glow
- All players see the active speaker in their Player Viewer
- Click again to deselect

### Speaker Wheel (Quick Selection)

Hold the **Speaker Wheel keybind** (configure in FoundryVTT settings):
- Radial menu appears around cursor
- Move mouse toward speaker portrait
- Release key to select
- Perfect for rapid speaker switching during dialogue

### Hiding Speaker Names

Toggle whether a speaker's name is visible to players:
- Hover over a speaker portrait in the GM Sidebar
- Click the name visibility toggle button (eye icon)
- The portrait remains visible to players, but the name is hidden
- Click again to restore the name
- Useful for mystery reveals or unnamed characters

### Removing Speakers

- Click the X button on any speaker portrait
- Or click "Clear All NPCs" to remove all speakers
- Or use the Scene Editor to replace all speakers at once

## Participant Management

Participants are player characters you want to include in skill checks and challenges.

### Adding Participants

**Add All PCs**
- Click "Add All PCs" button
- Adds every PC actor in the world owned by players

**Add Party Members**
- Click "Add Party Members" button
- Adds actors from the party (if using party system)

**Drag & Drop**
- Drag PC actors from Actors sidebar
- Drop onto the PCs section

### Selecting Participants

- Click checkboxes next to participant names
- Or click "Select All" to select everyone
- Selected participants receive skill check requests

### Removing Participants

- Click X on individual participants
- Or click "Clear All PCs" to remove everyone

## Skill Checks

### Basic Skill Check Request

1. Add and select participants
2. Set DC using input field or presets
3. Click a skill button
4. Selected participants receive roll requests

### DC Management

**Manual DC Entry**
- Type DC value in the input field
- Click "Add DC" or press Enter

**DC Presets**
- Click "DC Presets" button to open preset manager
- Add frequently-used DCs with names
- Click preset buttons for instant DC setting

**System DC Tables**
- Click difficulty buttons (Easy, Medium, Hard, etc.)
- DC is calculated based on party level
- Different tables for D&D 5e vs PF2e

### Secret Rolls

- Toggle "Secret" checkbox before requesting
- Players roll normally but only GM sees results
- Useful for Perception, Insight, Stealth checks

### Allow Only One

- Toggle the "Allow Only One" button before requesting
- Only the **first** player to complete the roll has it count
- Subsequent rolls from the same batch are ignored
- Useful for competitive checks or when only the fastest response matters

### Quick Skill Buttons

- Pre-configured buttons for common skills
- Configure via gear icon in skills section
- System-specific defaults (Perception, Stealth, etc.)

### Custom Skill Ordering

- **Drag skill buttons** within a category to reorder them
- **Drag category headers** to reorder entire categories
- Order is saved per world and persists across sessions
- Revert to defaults by dragging back to original positions

### Batch Skill Checks

Select multiple skills to request at once:
1. Select participants
2. Set DC
3. Click multiple skill buttons
4. All requests sent together

### Skill Check by Category

Skills organized by category:
- **Physical**: Athletics, Acrobatics
- **Social**: Persuasion, Deception, Intimidation
- **Magical**: Arcana, Religion, Nature
- **Utility**: Investigation, Perception, Insight

### Request Rolls from Journal Text

1. Select text in journal containing skill checks (e.g., "DC 15 Perception")
2. Press the "Request Rolls from Selection" keybind
3. StoryFrame parses checks and opens dialog
4. Select participants and send requests

Format: `[[/check <skill> DC:<dc> secret]]` or similar inline check syntax

## Challenge System

Create multi-option challenges where players choose their approach.

### Creating a Challenge

1. Click "Present Challenge" button
2. Enter challenge name
3. Add options (each represents a different approach)
4. For each option, add skills with DCs
5. Set minimum proficiency (optional)
6. Click "Present Challenge"

### Challenge Options

Each option can have:
- Multiple skill choices
- Different DCs per skill
- Proficiency requirements (PF2e: Trained/Expert/Master/Legendary, D&D 5e: Proficient/Expertise)
- Secret rolls toggle

### Challenge Library

Save challenges for reuse:
1. When creating challenge, check "Save to library"
2. Access saved challenges from "Challenges" button
3. Click saved challenge to present to players
4. Edit or delete from library

### Creating Challenges from Journal Text

1. Select text in journal with multiple skill checks
2. Press "Create Challenge from Selection" keybind
3. StoryFrame creates challenge with options
4. Optionally save to library

### Monitoring Challenge Progress

- Active challenges appear in Challenges tab
- See which players have rolled for which options
- Clear challenges when complete

## Scene Management

Save and restore speaker configurations.

### Creating a Scene

1. Add speakers to the sidebar
2. Click "Save Speakers as Scene" button (bookmark icon)
3. Enter scene name
4. Click "Create Scene"

### Scene Editor

Click "Manage Speaker Scenes" to open the Scene Editor:
- View all saved scenes
- Edit scene speakers
- Add speakers from current session
- Add from journal images/actors
- Delete scenes

### Loading a Scene

From saved scenes list:
- Click scene name to load speakers
- Replaces current speakers
- Useful for recurring NPCs or locations

## Advanced Features

### Pending Rolls Monitoring

View pending rolls in the **PCs tab** (bottom of the participant list):
- See all outstanding requests
- Who needs to roll
- What they're rolling
- Cancel individual requests
- Cancel all requests

### Player Viewer Control

Control player viewers:
- "Open on Players" - Opens viewer for all players
- "Close on Players" - Closes viewer for all players
- Useful for gaining attention or cleaning up

### Integration with Journal Text Enrichers

StoryFrame recognizes inline skill checks:
- `[[/check perception DC:15]]`
- `[[/check stealth DC:12 secret]]`
- Select and parse these automatically

### Proficiency Filtering (PF2e)

For Pathfinder 2e:
- Options can require minimum proficiency
- Players without proficiency see locked options
- Encourages strategic skill selection

### Lore Skills (PF2e)

- Add custom lore skills in challenge builder
- Players with matching lore can use them
- Expands skill options beyond standard list

## Best Practices

### Narrative Flow

- Use Speaker Wheel for rapid dialogue switching
- Save scenes for recurring locations/NPCs
- Keep speaker count manageable (3-6)

### Skill Checks

- Use DC presets for consistency
- Group related checks in challenges
- Secret rolls for perception-type checks
- Batch similar checks (everyone rolls Stealth together)

### Challenges

- 2-4 options is ideal
- Mix skill types for variety
- Use proficiency requirements sparingly
- Save templates for recurring challenge types

### Performance

- Clear speakers when scene ends
- Cancel pending rolls when moving to new scene
- Don't leave challenges active indefinitely

## Troubleshooting

### Players Not Receiving Requests

- Check that players are added to participants list
- Verify players are online (grey name = offline)
- Ensure socketlib module is active
- Check player has the skill (warning shows missing skills)

### Speaker Not Syncing

- Verify socketlib is enabled
- Check scene flags are saving (F12 console)
- Try reopening sidebar

### Journal Not Showing Actors

- Ensure journal has actor links or references
- Actor must exist in world (not deleted)
- Journal must be rendered (open)

## Next Steps

- [Player Guide](Player-Guide) - Share with your players
- [Challenge System](Challenge-System) - Deep dive into challenges
- [Speaker Wheel](Speaker-Wheel) - Master quick speaker selection
- [Scene Editor](Scene-Editor) - Advanced scene management

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
