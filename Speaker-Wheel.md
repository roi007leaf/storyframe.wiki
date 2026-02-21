# Speaker Wheel

Quick guide to the radial speaker selection system.

## Overview

The Speaker Wheel is a radial menu for rapid speaker selection during dialogue and narration. Hold a keybind and move your mouse to quickly switch between speakers without clicking.

## What is the Speaker Wheel?

A **radial menu** that appears around your cursor for rapid speaker selection. It operates in two modes depending on whether you have saved speaker scenes:

**With saved speaker scenes (two-level navigation):**
1. First level shows your saved speaker scenes arranged in a circle
2. Move mouse to a scene and release to drill into it
3. Second level shows that scene's speakers
4. A **Back** option lets you return to the scene list

**Without saved scenes (direct speaker selection):**
- Shows all current speakers directly
- Single level — move mouse to speaker and release

**Perfect For:**
- Fast-paced dialogue
- Multiple NPC conversations
- Dramatic reveals
- Loading a scene's speakers mid-session without opening the GM Sidebar

## Setup

### Configure Keybind

1. Open FoundryVTT Settings
2. Go to "Configure Controls"
3. Find "Module Keybindings"
4. Locate "**Speaker Selection Wheel**"
5. Click to set your keybind
6. Common choices: Middle Mouse Button, Side Mouse Button, Modifier+Key

### Adding Speakers

The wheel shows current speakers from GM Sidebar:
1. Add speakers to GM Sidebar (any method)
2. At least one speaker needed for wheel to work
3. Wheel updates automatically as you add/remove speakers

## Using the Speaker Wheel

### Basic Usage

1. **Hold** the configured keybind
2. Radial menu appears around cursor
3. **Move mouse** toward desired speaker
4. Speaker highlights when mouse near it
5. **Release keybind** to select
6. Speaker becomes active

### Tips

- **Hold, don't tap** - Must hold key down
- **Smooth movement** - Move mouse smoothly toward target
- **Release to confirm** - Releasing selects highlighted speaker
- **Cancel** - Release with mouse in center to cancel

### Advanced Techniques

**Quick Swap:**
- Hold key briefly
- Flick toward speaker
- Release immediately
- Practice for speed

**Visual Scanning:**
- Hold key down
- Scan all speakers
- Choose best option
- Release to select

**Narrator Mode:**
- Hold and release without movement
- Deselects active speaker
- Useful for "narrator voice" moments

**Edit Speaker Name from Wheel:**
- While the wheel is open, you can edit a speaker's name directly
- This lets you rename NPCs on the fly without opening the GM Sidebar

**Scene Loading via Wheel:**
- If saved scenes exist, the wheel shows scenes first
- Select a scene to see its speakers
- Selecting a speaker from that scene loads it as the active speaker
- Use the **Back** option to return to the scene list without selecting

## Visual Design

### Wheel Layout

- Speakers arranged in circle
- Evenly spaced
- Rotates as more speakers added
- Center shows "Back" option (deselect)

### Highlighting

- Speaker portrait enlarges when targeted
- Visual feedback before selection
- Clear indication of current target

### Positioning

- Appears centered on cursor
- Works anywhere on screen
- Not blocked by UI elements
- Follows mouse if you move while holding

## Best Practices

### Dialogue Performance

- Practice during prep
- Smooth transitions between speakers
- Use for emotional beats
- Faster than clicking portraits

### Party Conversations

Multiple NPCs talking:
1. Set up speakers in advance
2. Use wheel for rapid switching
3. Maintains flow
4. Players see seamless dialogue

### Combat Narration

Describe multiple perspectives:
1. Active combatants as speakers
2. Switch between viewpoints
3. Enhance immersion
4. Quick enough for combat pace

## Troubleshooting

### Wheel Not Appearing

**Check Configuration:**
- Keybind set correctly?
- Try different key
- Test in Configure Controls

**Check Speakers:**
- At least one speaker added?
- Wheel needs speakers to display
- Add test speaker

**Check Holding:**
- Must hold key, not tap
- Hold for at least 0.5 seconds
- Try holding longer

### Can't Select Speaker

**Movement:**
- Move mouse far enough from center
- Target speaker should highlight
- Try larger movement

**Release Timing:**
- Release while targeting speaker
- If released too early, cancels
- Practice timing

### Wrong Speaker Selected

**Precision:**
- Slow down mouse movement
- Wait for clear highlight
- Ensure target is highlighted before release

**Sensitivity:**
- Adjust mouse sensitivity
- Use deliberate movements
- Practice improves accuracy

### Performance Issues

**Too Many Speakers:**
- Wheel designed for 2-8 speakers
- 10+ may feel crowded
- Consider reducing speaker count

**UI Lag:**
- Check overall Foundry performance
- Close unnecessary modules
- Check system resources

## Alternatives

If wheel doesn't suit your style:

**Click Selection:**
- Click portraits in GM Sidebar
- More deliberate
- Easier for some users

## Related Features

- [Speaker Management](Speaker-Management) - Managing speakers
- [GM Guide](GM-Guide) - Complete GM documentation
- [Quick Start Guide](Quick-Start-Guide) - Getting started

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
