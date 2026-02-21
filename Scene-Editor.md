# Scene Editor

Complete guide to saving and managing speaker scenes in StoryFrame.

## Overview

The Scene Editor allows GMs to save speaker configurations for quick loading. Perfect for recurring locations, character groups, or pre-planned encounters.

## What is a Speaker Scene?

A **Speaker Scene** is a saved configuration containing:
- List of speakers (NPCs)
- Speaker names
- Speaker images/portraits
- Order of speakers

**Use Cases:**
- Recurring tavern NPCs
- Council members in royal court
- Party of adventurers
- Shop keepers in marketplace
- Any group you'll interact with multiple times

## Creating Scenes

### Quick Save from Current Speakers

1. Add speakers to GM Sidebar
2. Click "**Save Speakers as Scene**" button (bookmark icon)
3. Enter scene name
4. Click "Create Scene"

Saves all current speakers in current order.

### Using the Scene Editor

For more control:

1. Click "**Manage Speaker Scenes**" button
2. Scene Editor window opens
3. Click "**Create Speaker Scene**"
4. Build scene using editor tools

## Scene Editor Interface

### Layout

The Scene Editor has three main sections:

**Left Column: Current Speakers**
- Shows speakers in this scene
- **Drag speakers to reorder** them within the list
- Remove individual speakers with the X button
- Drop zone for adding via drag & drop from Actors sidebar

**Middle Column: Current Session**
- "Add current speakers" button
- Pulls from currently active GM Sidebar speakers
- Quick way to add from active session

**Right Columns: Source Lists**
- **Journal Images**: Images from open journal
- **Journal Actors**: Actors referenced in journal
- Click any to add to scene

### Building a Scene

**Scene Name** (Required)
- Descriptive name for quick identification
- Example: "Tavern NPCs", "City Council", "Forest Encounters"

**Adding Speakers:**
- Drag actors from anywhere in Foundry
- Click journal actors/images
- Click "Add current speakers" for bulk add
- Manual entry (if needed)

**Organizing:**
- Order matters for display
- Top-to-bottom = left-to-right in gallery
- Plan logical order (importance, seating, etc.)

### Source Options

**Journal Images**
- All images from currently open journal
- Click to add to scene
- Prompted for name
- Perfect for custom art

**Journal Actors**
- Actor references in open journal
- Click to add directly
- Uses actor name and portrait
- Links to actor data

**Current Speakers**
- Whatever's in GM Sidebar now
- Bulk import with one click
- Useful after improvised session

**Drag & Drop**
- Drag actors from Actors sidebar
- Drop onto "Drag actors here" zone
- Most flexible method

## Managing Scenes

### Scene List

View all saved scenes:
- Shows in "Saved Scenes" section of GM Sidebar
- Count displayed
- Alphabetically sorted

### Loading a Scene

**From GM Sidebar:**
1. Look in "Saved Scenes" list
2. Click scene name
3. Speakers loaded immediately
4. Replaces current speakers

**Effects:**
- Current speakers cleared
- Scene speakers loaded
- Players see new gallery
- Active speaker cleared (select new one)

### Editing Scenes

1. Click "**Manage Speaker Scenes**"
2. Find scene in list
3. Click edit button (pencil icon)
4. Modify speakers
5. Click "Save Changes"

**What You Can Edit:**
- Scene name
- Speaker list
- Speaker order
- Add/remove speakers

### Deleting Scenes

1. Open Scene Editor
2. Find scene
3. Click delete button (X)
4. Confirm deletion
5. Permanent removal

## Advanced Scene Usage

### Templates

Create template scenes:
- "2 Person Dialogue" - Generic placeholders
- "Shop Setup" - Shopkeeper + guards
- "Court Session" - All officials
- Load and customize as needed

### Variations

Save variations of same location:
- "Tavern Day" vs "Tavern Night"
- "Council Friendly" vs "Council Hostile"
- Different NPCs for different story states

### Cross-Scene Usage

Scenes aren't tied to Foundry scenes:
- Save once, use anywhere
- "Merchant Guild" works in any city
- Character groups travel with you

### Partial Updates

You don't have to replace all speakers:
- Load scene
- Manually add extra NPCs
- Scene provides foundation
- Customize as needed

## Scene vs Foundry Scene

**Important:** Speaker Scenes ≠ Foundry Scenes

**Foundry Scene:**
- Map/battle grid
- Tokens, walls, lights
- Separate concept

**Speaker Scene (StoryFrame):**
- Just the speaker list
- Can use in any Foundry scene
- Or no scene at all
- Narrative tool

## Best Practices

### Naming Conventions

Good names:
- "Tavern - Sleeping Giant" (specific location)
- "Council of Seven" (specific group)
- "Act 2 Merchants" (story chapter)

Avoid:
- "Scene 1" (not descriptive)
- "NPCs" (too vague)
- "Stuff" (unhelpful)

### Organization

Group related scenes:
- Prefix with location: "Tavern - ...", "Castle - ..."
- Prefix with chapter: "Act 1 - ...", "Quest 2 - ..."
- Consistent naming helps finding

### Maintenance

- Delete unused scenes
- Update when NPCs change
- Archive old story arc scenes
- Keep library manageable (10-20 scenes typical)

### Preparation

Create scenes during prep:
- Read session notes
- Identify recurring NPCs
- Build scenes in advance
- Session runs smoother

## Common Workflows

### Recurring Location

1. First visit: Add NPCs manually
2. End of session: Save as scene
3. Future visits: Load scene
4. Instant setup

### Story Arc

1. Beginning: Create scenes for main NPCs
2. During arc: Update as story evolves
3. Arc end: Archive or delete
4. New arc: Create fresh scenes

### Improvisation

1. Session: Add NPCs on the fly
2. Session end: Review GM Sidebar
3. If recurring: Save as scene
4. If one-time: Skip saving

### Pre-Planning

1. Read module/adventure
2. Identify NPC groups
3. Create scenes in advance
4. Load during session

## Troubleshooting

### Scene Not Loading

- Check that scene exists in list
- Verify speakers still exist (not deleted actors)
- Try re-creating scene
- Check console (F12) for errors

### Speakers Missing After Load

- Actor may have been deleted
- Shows "Actor Deleted" placeholder
- Can still use as speaker
- Or remove and add new speaker

### Can't Edit Scene

- Ensure you're GM
- Check you're in Scene Editor
- Try closing and reopening editor

### Wrong Speakers Loading

- Verify scene name matches intent
- Check you clicked correct scene
- Scene may need updating

### Scene Won't Save

- Check scene name is provided
- Ensure at least one speaker added
- Verify world permissions
- Check storage limits (unlikely)

## Related Features

- [Speaker Management](Speaker-Management) - Managing speakers
- [GM Guide](GM-Guide) - Complete GM documentation
- [Quick Start Guide](Quick-Start-Guide) - Getting started

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
