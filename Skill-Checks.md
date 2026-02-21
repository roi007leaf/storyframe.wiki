# Skill Checks & DC Management

Complete guide to requesting skill checks and managing DCs in StoryFrame.

## Table of Contents

- [Overview](#overview)
- [Basic Skill Check Requests](#basic-skill-check-requests)
- [DC Management](#dc-management)
- [Quick Skill Buttons](#quick-skill-buttons)
- [Batch Operations](#batch-operations)
- [Secret Rolls](#secret-rolls)
- [Journal Text Parsing](#journal-text-parsing)
- [System-Specific Features](#system-specific-features)

## Overview

StoryFrame streamlines skill check coordination by:
- Requesting rolls from specific players
- Setting DCs automatically
- Monitoring roll completion
- Supporting secret rolls
- Parsing checks from journal text

## Basic Skill Check Requests

### Prerequisites

1. Add participants (PCs) to the GM Sidebar
2. Select which participants should roll (checkboxes)
3. Set a DC

### Requesting a Roll

1. Select PCs using checkboxes (or "Select All")
2. Enter or select a DC
3. Click the skill button (e.g., "Perception")
4. Requests sent to selected players immediately

### What Players Receive

- Player Sidebar opens automatically
- Shows skill name and DC (unless secret)
- One-click to execute roll
- Uses character sheet's roll dialog

### Monitoring Requests

View pending rolls in the **PCs tab** (below the participant list):
- Which players haven't rolled yet
- What they're rolling
- DC values
- Option to cancel individual or all requests

## DC Management

### Manual DC Entry

Type DC in the input field:
- Enter number (1-60)
- Press Enter or click away
- DC is ready for next check request

### DC Presets

Save frequently-used DCs for quick access:

**Creating Presets:**
1. Click "**DC Presets**" button
2. Enter DC value and name
3. Click "Add"
4. Preset appears as button

**Using Presets:**
- Click preset button
- DC automatically set
- Ready to request checks

**Managing Presets:**
- Edit by clicking preset in manager
- Delete with X button
- Presets saved per world

**Common Presets:**
- Easy/Medium/Hard by party level
- Passive Perception (10 + modifier)
- Common story DCs (10, 15, 20)

### System DC Tables

Both D&D 5e and PF2e have difficulty tables:

**D&D 5e:**
- Very Easy
- Easy
- Medium
- Hard
- Very Hard
- Nearly Impossible

**Pathfinder 2e:**
- Trivial
- Low
- Low-Medium
- Standard
- Medium-High
- High
- Extreme

Click difficulty button and DC is calculated based on party level.

## Quick Skill Buttons

### Default Configuration

System-specific skills pre-configured:

**D&D 5e:** Perception, Insight, Stealth, Persuasion, Investigation, Athletics

**PF2e:** Perception, Deception, Diplomacy, Intimidation, Stealth, Performance

### Customizing Quick Skills

1. Click the **gear icon** in skills section
2. Select which skills to show as buttons
3. Changes save automatically
4. Affects all GMs in the world

### Skill Categories

Skills organized by type:
- **Physical**: Athletics, Acrobatics, etc.
- **Magical**: Arcana, Religion, Nature, etc.
- **Social**: Persuasion, Deception, Intimidation, etc.
- **Utility**: Investigation, Perception, Insight, etc.

Click category headers to see all skills in that category.

### Custom Skill Ordering

Reorder skill buttons to match your preferred workflow:

- **Drag a skill button** within its category to reorder it
- **Drag a category header** to reorder entire categories
- Changes save automatically per world and persist across sessions
- All GMs in the world share the same order

## Batch Operations

### Multiple Skills, Same DC

Request several checks at once:
1. Select participants
2. Set DC
3. Click first skill button
4. Click second skill button
5. Click third skill button
6. All requests sent together

Players receive multiple pending rolls.

### Multiple DCs, Same Skill

Currently requires individual requests:
1. Set first DC, click skill
2. Set second DC, click skill
3. Repeat as needed

### Select All Participants

Checkbox at top of PC list:
- Click to select/deselect all
- Useful for group checks
- Shows "X of Y selected" count

## Allow Only One

### What it Does

The **Allow Only One** toggle limits a roll batch so that only the first player to complete a roll has it count. All other players' rolls for the same request are discarded.

### When to Use

- Competitive checks where only the fastest or first matters
- "Whoever reacts first" narrative situations
- Racing scenarios

### Enabling

1. Toggle the "Allow Only One" button in the PCs tab
2. Set DC and select participants normally
3. Send the skill check request
4. Only the first roll received is registered

## Secret Rolls

### When to Use Secret Rolls

- Perception (finding hidden things)
- Insight (detecting lies)
- Stealth (GM determines if spotted)
- Investigation (player shouldn't know if they missed clues)

### Requesting Secret Rolls

1. Select participants
2. Set DC
3. **Check "Secret" box**
4. Click skill button

### How Secret Rolls Work

**Player Experience:**
- Sees "Secret" badge on request
- Rolls normally
- Sees their total result

**GM Experience:**
- Sees roll results
- Sees success/failure vs DC
- Players don't know if they succeeded
- Perfect for information rolls

### Secret Roll Results

GM sees results in:
- Chat (if system displays there)
- Pending rolls in PCs tab update after roll
- Can narrate accordingly

## Journal Text Parsing

### Inline Check Format

Write checks in journals using formats like:
- `[[/check perception DC:15]]`
- `[[/check stealth DC:12 secret]]`
- System enrichers for skill checks

### Parsing from Selection

1. Open journal with skill checks
2. Select text containing checks
3. Press "**Request Rolls from Selection**" keybind
4. StoryFrame finds all checks in selection
5. Dialog shows found checks
6. **Optionally remove individual checks** by clicking the X next to each one
7. Select participants
8. Send all requests

**Advantages:**
- Prepare checks in advance
- Request multiple checks instantly
- No manual DC entry
- Secret rolls preserved from markup
- Trim unwanted checks before sending

### Supported Formats

StoryFrame recognizes:
- Custom check enrichers
- DC notation
- Secret flags
- Skill names (system-aware)

## System-Specific Features

### D&D 5e

**Skills:**
- All standard 5e skills
- Ability saves (Strength Save, Dexterity Save, etc.)
- Grouped by ability

**DC Tables:**
- Based on typical party level
- Aligned with DMG difficulty guidelines

**Proficiency:**
- Basic proficiency/expertise (for future use)

### Pathfinder 2e

**Skills:**
- All standard PF2e skills
- Lore skills (custom entry)
- Actions tied to skills

**DC Tables:**
- Party level-based
- Aligned with Core Rulebook

**Proficiency Levels:**
- Untrained, Trained, Expert, Master, Legendary
- Used in Challenge System for requirements
- Filters available actions

**Actions:**
- Skills with multiple actions (e.g., Deception: Lie, Feint)
- Click skill to see action options
- Request specific action or basic skill check

## Advanced Features

### Offline Player Handling

- Offline players shown with grey names
- Requests still sent (waiting for login)
- No timeout - request persists
- GM sees who's offline

### Missing Skill Warnings

If player doesn't have requested skill:
- Warning shown to GM
- Request not sent to that player
- Other selected players still receive request
- Useful validation

### Canceling Requests

**Individual Cancel:**
- Pending Rolls tab
- Click X on specific request
- Only that player's request canceled

**Cancel All:**
- Click "Cancel All" button
- Clears all pending requests
- Useful when moving to new scene

## Best Practices

### Group Checks

- Use "Select All" for universal checks
- Common for Perception, Stealth, Initiative-style checks

### Targeted Checks

- Select specific PCs for story-relevant rolls
- Face character for Persuasion
- Scout for Stealth/Perception

### DC Consistency

- Save common DCs as presets
- Use same DC for same challenge across sessions
- Players appreciate consistency

### Secret Roll Guidelines

- Use when success/failure knowledge would spoil
- Don't overuse - reduces player agency
- Great for passive checks

## Troubleshooting

### Player Not Receiving Request

- Check player is selected (checkbox)
- Verify player is online (not grey)
- Confirm player has the skill
- Check socketlib is enabled

### Wrong Skill Appearing

- Verify system skill names
- Check for typos in custom requests
- System adapter maps names automatically

### DC Not Applying

- Ensure DC is set before clicking skill
- Try manual entry if presets not working
- DC shows in input field when set

### Rolls Not Clearing

- Players must complete roll
- Check player sidebar is open
- Try canceling and resending

## Related Features

- [Challenge System](Challenge-System) - Multi-option skill challenges
- [GM Guide](GM-Guide) - Complete GM documentation
- [Player Guide](Player-Guide) - How players respond

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
