# Speaker Management

Comprehensive guide to managing speakers in StoryFrame.

## Overview

Speakers are NPC characters whose portraits are displayed to players. StoryFrame synchronizes the active speaker across all connected clients, creating a unified storytelling experience.

## Adding Speakers

### Method 1: Drag & Drop from Actors

The fastest method for existing actors:

1. Open the Actors sidebar (right panel in Foundry)
2. Find the NPC actor you want
3. Drag it onto the GM Sidebar's NPC section
4. Portrait appears immediately

**Advantages:**
- Uses actor's existing portrait
- Automatically uses actor name
- Maintains link to actor data

### Method 2: From Journal Actors

When reading prepared journals with actor mentions:

1. Open a journal entry
2. Look for "Journal Actors" section in GM Sidebar
3. Click any actor name to add
4. Perfect for pre-planned scenes

**How It Works:**
- StoryFrame scans journal for `@Actor[...]` links
- Extracts actors and displays them
- One-click adding while reading

### Method 3: From Journal Images

For journals with embedded portraits:

1. Open journal with character images
2. Check "Journal Images" section in GM Sidebar
3. Click any image to add as speaker
4. You'll be prompted for a name

**Use Cases:**
- Custom art not linked to actors
- Guest NPCs
- Quick improvisation

### Method 4: Manual Entry

Maximum flexibility for on-the-fly creation:

1. Click the "**Add NPC**" button (+ icon)
2. Enter speaker name
3. Optionally enter image path or URL
4. Click "Add"

**Image Sources:**
- Local files: `path/to/portrait.png`
- URLs: `https://example.com/image.jpg`
- Leave blank for default mystery-man icon

## Active Speaker Selection

### Click to Activate

- Click any speaker portrait in the GM Sidebar
- That speaker becomes "active"
- Visual highlight appears (border/glow)
- All players see this speaker highlighted
- Click again to deselect

### Speaker Wheel (Quick Selection)

For rapid speaker switching during dialogue:

1. Configure keybind in FoundryVTT Settings > Module Keybindings
2. Hold the keybind
3. Radial menu appears around cursor
4. Move mouse toward desired speaker
5. Release keybind to select

**Perfect For:**
- Fast-paced dialogue between multiple NPCs
- Dramatic reveals
- Combat narration with multiple speakers

See [Speaker Wheel](Speaker-Wheel) for details.

## Managing Speakers

### Hiding a Speaker's Name

You can show a speaker's portrait to players without revealing their name:

- Hover over a speaker portrait in the GM Sidebar
- Click the **name visibility toggle** button (eye icon)
- The portrait remains visible; the name is hidden from players
- A visual indicator shows the name is currently hidden
- Click again to restore the name

**Use cases:**
- Mystery characters whose identity is a secret
- Unnamed monsters or creatures
- Dramatic reveals ("The cloaked figure is...")

### Removing Individual Speakers

- Hover over speaker portrait
- Click the **X** button that appears
- Speaker removed from all clients

### Clearing All Speakers

- Click "**Clear All NPCs**" button
- Confirms before clearing
- Removes all speakers at once
- Useful when changing scenes

### Reordering Speakers

Speakers appear in the order they were added. To control order, use the **Scene Editor**:
- Build your speaker list in the Scene Editor with the desired order
- Load the scene to set speakers in that order
- Or remove and re-add speakers in the desired sequence

## Speaker Persistence

### Session Persistence

Speakers persist within a session:
- Survive GM Sidebar close/reopen
- Remain when switching journals
- Clear when you close all journals or manually clear

### Scene-Based Persistence

Speakers are tied to the current Foundry scene:
- Stored in scene flags
- Different scenes can have different speakers
- Changing scenes clears speakers (by design)

### Saving Speakers for Reuse

Use the Scene Management feature:
1. Set up speakers you want to save
2. Click "**Save Speakers as Scene**" (bookmark icon)
3. Name your scene (e.g., "Tavern NPCs")
4. Load anytime from saved scenes list

See [Scene Editor](Scene-Editor) for details.

## Advanced Speaker Features

### Actor Data Integration

When adding from actors:
- Uses actor's portrait automatically
- Name pulled from actor
- If actor deleted, shows "Actor Deleted" placeholder

### Non-Actor Speakers

You can add speakers without actor backing:
- Manual entry with just name + image
- Perfect for one-time NPCs
- No need to create full actors

### Multiple Speakers in Gallery

Display as many speakers as needed:
- Typical: 2-6 speakers
- All visible to players simultaneously
- One is "active" at a time
- Others remain visible for context

## Player View Synchronization

### What Players See

When you add/change speakers:
- Player Viewer auto-opens (if closed)
- Speaker gallery updates instantly
- Active speaker is highlighted
- Synchronized across all connected clients

### Player Viewer Behavior

- Opens automatically when speakers added
- Closes when all speakers cleared
- Players can close manually (reopens if you send more)
- Layout choice (grid/list/horizontal) is per-player

## Best Practices

### Narrative Flow

- Add speakers at scene start
- Use Speaker Wheel for dialogue
- Keep gallery to 3-6 speakers for clarity
- Clear between major scene changes

### Performance

- Gallery renders efficiently
- No limit on speaker count (but UI gets crowded)
- Images load once and cache
- No performance impact from active speaker changes

### Organization

- Name speakers clearly ("Guard Captain", not "Guard 1")
- Use high-quality, clear portraits
- Square images work best (aspect ratio maintained)
- Save recurring speaker groups as scenes

## Common Workflows

### Pre-Planned Scene

1. Open journal with scene notes
2. Add all actors from "Journal Actors"
3. Set first speaker as active
4. Begin narration

### Improvised Encounter

1. Quickly add NPC via manual entry
2. Use placeholder image or leave blank
3. Set as active immediately
4. Continue without interruption

### Recurring Location (Tavern, Court, etc.)

1. Create speaker scene in advance
2. Load scene when returning
3. All NPCs appear instantly
4. Focus on narration, not setup

## Troubleshooting

### Speaker Not Appearing for Players

- Check that socketlib is enabled
- Verify players have Player Viewer open (it auto-opens)
- Try clearing and re-adding
- Check console (F12) for errors

### Image Not Loading

- Verify image path is correct
- Check image is accessible (permissions)
- Try a different image format (PNG, JPG, WebP all work)
- Use full URL for external images

### Speaker Wheel Not Working

- Check keybind is configured
- Ensure you're holding (not tapping) the key
- At least one speaker must be added
- See [Speaker Wheel](Speaker-Wheel) for detailed troubleshooting

### Deleted Actor Issues

If actor deleted from world:
- Shows "Actor Deleted" in portrait
- Can still use as speaker
- Remove and add manually if needed
- Or recreate actor with same name

## Related Features

- [Speaker Wheel](Speaker-Wheel) - Quick radial selection
- [Scene Editor](Scene-Editor) - Save speaker configurations
- [GM Guide](GM-Guide) - Complete GM documentation

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
