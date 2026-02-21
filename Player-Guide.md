# Player Guide

Complete guide for players using StoryFrame.

## Table of Contents

- [Overview](#overview)
- [Player Viewer](#player-viewer)
- [Player Sidebar](#player-sidebar)
- [Responding to Skill Checks](#responding-to-skill-checks)
- [Handling Challenges](#handling-challenges)
- [Interface Elements](#interface-elements)

## Overview

StoryFrame provides players with synchronized displays showing:
- Active NPC speakers with portraits
- Pending skill check requests
- Multi-option challenges

Everything syncs automatically when the GM makes changes - no manual refreshing needed!

## Player Viewer

### Opening the Player Viewer

**Automatic Opening**
- Opens automatically when GM sends speakers, checks, or challenges
- No need to manually open

**Manual Opening**
- Click the **StoryFrame** button in token controls (left toolbar)
- Or wait for GM to send content

### What You See

The Player Viewer displays:
- **Active Speaker**: Highlighted NPC portrait with border/glow
- **Speaker Gallery**: All NPCs in the current scene
- **Visual Focus**: Clear indication of who's talking

### Layout Options

Click the layout toggle button to switch between:
- **Grid Layout**: Portraits in a grid
- **List Layout**: Vertical list with larger portraits
- **Horizontal Layout**: Horizontal strip of portraits

### Closing the Viewer

- Click the X button to close
- Viewer automatically closes when GM clears all content
- Automatically reopens when new content arrives

## Player Sidebar

### When It Opens

The Player Sidebar automatically opens when:
- GM requests a skill check from you
- GM presents a challenge
- You have pending rolls or active challenges

### Sidebar Tabs

The Player Sidebar has two tabs:

**Challenges Tab** (default)
- Shows all active multi-option challenges
- Each challenge can be **collapsed or expanded** individually by clicking its header
- Multiple challenges can be active at once; each appears separately
- Options may be locked if you lack required proficiency

**Rolls Tab**
- Shows all pending skill checks the GM requested from you
- Click to roll immediately
- Shows DC if not a secret roll
- Request disappears after you complete the roll

**No Pending Actions**
- When no rolls or challenges are pending, shows a "Waiting for GM..." message

## Responding to Skill Checks

### Basic Skill Check

When the GM requests a skill check:

1. **Notification**: Player Sidebar opens/updates
2. **View Request**: See skill name and DC (if not secret)
3. **Click to Roll**: Click the skill name or roll button
4. **Roll Dialog**: Your character sheet roll dialog opens
5. **Complete Roll**: Roll as normal
6. **Auto-Clear**: Request disappears from sidebar

### Secret Rolls

For secret checks (GM sees result, you don't):
- You see "Secret" badge
- Roll normally
- You see your roll result
- GM sees if you succeeded/failed
- Common for Perception, Insight, Investigation

### Multiple Pending Rolls

If you have multiple requests:
- All appear in the sidebar
- Roll them in any order
- Each clears after rolling
- No need to complete all at once

### Offline Handling

If you're offline when GM requests:
- Request waits for you
- Appears when you log in
- No timeout - take your time

## Handling Challenges

### Challenge Display

When GM presents a challenge:
1. Player Sidebar shows the challenge
2. Challenge name appears at top
3. All options are listed below
4. Each option shows its skill requirements

### Understanding Options

Each challenge option shows:
- **Skill Names**: What you can roll
- **DC Values**: Target numbers
- **Proficiency Requirements**: Required training level (if any)
- **Lock Status**: Whether you can use this option

### Locked Options

Options may be locked if:
- You don't meet proficiency requirements
- Shows "Insufficient Proficiency" message
- Can still view requirements
- Encourages character specialization

### Rolling for a Challenge

1. Review all available options
2. Choose your approach
3. Click a skill name within that option
4. Complete the roll in your character sheet
5. GM sees your result

### Strategy Tips

- Read all options before rolling
- Consider which skills your character excels at
- Proficiency requirements favor specialists
- Discuss strategy with other players
- You can usually only roll once per option

## Interface Elements

### Icons & Buttons

- **StoryFrame Button** (Token Controls): Opens Player Viewer
- **Layout Toggle**: Switch between grid/list/horizontal
- **Close Button**: Close viewer or sidebar

### Visual Indicators

- **Active Speaker**: Highlighted border/glow effect
- **Secret Badge**: Indicates secret roll
- **Lock Icon**: Option unavailable due to proficiency
- **Pending Count**: Shows number of pending actions

### Color Coding

- **Green/Highlighted**: Active speaker
- **Grey Names**: Offline players (in GM view)
- **Red Locks**: Insufficient proficiency
- **Blue Badges**: Secret rolls

## Common Scenarios

### GM Requests Group Perception Check

1. Player Sidebar opens
2. Shows "Perception" check with DC
3. Click "Perception" to roll
4. Your roll dialog opens
5. Roll and see result
6. Request clears from sidebar

### Complex Multi-Option Challenge

1. GM presents "Navigate the Ruins" challenge
2. Sidebar shows 3 options:
   - **Climb the Wall**: Athletics DC 15
   - **Find Hidden Path**: Perception DC 12, Survival DC 13
   - **Negotiate with Guards**: Persuasion DC 16
3. You check your bonuses
4. Choose "Find Hidden Path"
5. Roll Perception (your higher skill)
6. GM narrates result

### Secret Stealth Check

1. GM requests Stealth (Secret)
2. You see "Stealth - Secret" in sidebar
3. Click to roll
4. You see your roll: "Stealth: 18"
5. GM sees if you succeed (DC hidden from you)
6. Request clears

## Tips for Players

### Maximize Effectiveness

- Keep Player Viewer open during sessions
- Don't close sidebar when not needed - it auto-manages
- Review all challenge options before choosing
- Communicate with party about skill coverage

### Understanding Secret Rolls

- You always see your roll total
- GM sees success/failure against DC
- Used when knowing if you succeeded would spoil things
- Common for Perception (spotting hidden things), Insight (detecting lies)

### Challenge Coordination

- Discuss options with party before rolling
- Consider who has best bonuses
- Proficiency requirements may limit choices
- Some options allow multiple skill choices

### Performance

- Viewer is lightweight - can stay open
- Automatically syncs with GM changes
- No need to refresh or reload
- Closes automatically when no content

## Troubleshooting

### Not Receiving Requests

- Check that you're online
- Verify GM added you to participants
- Check if your character has the skill (GM sees warnings for missing skills)
- Ask GM to resend

### Viewer Not Opening

- Click StoryFrame button in token controls
- Check that module is enabled
- Ask GM if they've sent speakers/checks
- Try refreshing page

### Can't Roll

- Ensure your character sheet works normally
- Verify you have the skill
- Check if option is locked (proficiency requirement)
- Ask GM to cancel and resend request

### Sidebar Stuck Open

- Complete pending rolls/challenges
- Click X to close manually
- Will reopen if more content arrives
- This is normal behavior

## Next Steps

- [GM Guide](GM-Guide) - Understand what GMs see
- [Challenge System](Challenge-System) - Deep dive into challenges
- [Troubleshooting](Troubleshooting) - Solve common issues

## Need Help?

- Ask your GM - they control most functionality
- [FAQ](FAQ) - Common questions
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
