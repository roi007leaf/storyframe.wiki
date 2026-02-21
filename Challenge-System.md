# Challenge System

Complete guide to creating and managing multi-option challenges in StoryFrame.

## Table of Contents

- [Overview](#overview)
- [What is a Challenge?](#what-is-a-challenge)
- [Creating Challenges](#creating-challenges)
- [Challenge Builder](#challenge-builder)
- [Challenge Library](#challenge-library)
- [Presenting Challenges](#presenting-challenges)
- [Player Experience](#player-experience)
- [Advanced Challenge Design](#advanced-challenge-design)

## Overview

The Challenge System allows GMs to create multi-option skill challenges where players choose their approach. Each option can require different skills, DCs, and proficiency levels, encouraging strategic decision-making and character specialization.

## What is a Challenge?

A **Challenge** consists of:
- **Name**: Description of the situation (e.g., "Infiltrate the Castle")
- **Image** (optional): Visual representing the challenge
- **Options**: Multiple approaches players can take (2-4 is recommended)
- **Skills per Option**: One or more skills that can be used for each approach

### Example Challenge

**Challenge:** "Cross the Chasm"

**Options:**
1. **Climb Down and Across**
   - Athletics DC 15
   - Requires: Proficient in Athletics

2. **Find Hidden Bridge**
   - Perception DC 12
   - Investigation DC 14
   - Requires: No proficiency requirement

3. **Convince Guide to Help**
   - Persuasion DC 16
   - Intimidation DC 18
   - Requires: No proficiency requirement

Players see all three options, review their character's skills, and choose the best approach for their character.

## Creating Challenges

### Quick Method: From Journal Text

1. Write skill checks in your journal
2. Select the text
3. Press "**Create Challenge from Selection**" keybind
4. Enter challenge name
5. Optionally save to library

StoryFrame creates options from the skill checks in your text.

### Manual Method: Challenge Builder

1. Click "**Present Challenge**" button in GM Sidebar
2. Enter challenge details
3. Add options and skills
4. Configure DCs and requirements
5. Present or save to library

## Challenge Builder

### Basic Information

**Challenge Name** (Required)
- Short, descriptive name
- Appears in player interface
- Examples: "Navigate the Ruins", "Convince the Guard", "Survive the Storm"

**Challenge Image** (Optional)
- Path to image file or URL
- Adds visual context for players
- Can pick from file browser

**Save to Library** (Checkbox)
- Check to save for future use
- Appears in Challenge Library
- Can be edited and reused

### Adding Options

**Option Structure:**
- Each option represents a different approach
- Options have descriptive labels (shown to players)
- Contains one or more skill choices

**Adding an Option:**
1. Click "**Add Another Option**"
2. Option appears with skill selectors
3. Label automatically generated (Option 1, Option 2, etc.)
4. Add skills to this option

### Adding Skills to Options

For each option, add skills:

1. **Select Skill** dropdown
2. **Enter DC** (1-60)
3. **Set Minimum Proficiency** (optional, PF2e only)
4. **Toggle Secret** (optional)

**Multiple Skills per Option:**
- Players can choose any skill in the option
- Different DCs per skill common
- Encourages variety

**Skill-Specific Actions (PF2e):**
- Some skills have multiple actions
- Select specific action or generic skill use
- Example: Deception > Lie vs Create a Diversion

### Proficiency Requirements (PF2e)

Set minimum proficiency for skill use:
- **Any**: No requirement (default)
- **Trained**: Basic proficiency
- **Expert**: Advanced training
- **Master**: High-level mastery
- **Legendary**: Ultimate expertise

Players without required proficiency see locked option.

### Secret Rolls

Toggle secret on individual skills:
- Players roll but don't know if they succeeded
- GM sees actual results
- Useful for information-gathering or stealth approaches

### Lore Skills (PF2e)

Add custom lore skills:
1. Type lore name in skill field
2. Set DC
3. Players with matching lore can use it

Example: "Engineering Lore", "Criminal Lore", "Academia Lore"

## Challenge Library

### Saving Challenges

When creating challenge:
1. Check "**Save to library**" box
2. Create/present challenge
3. Challenge stored in world settings
4. All GMs can access

### Accessing Saved Challenges

1. Click "**Challenges**" button in GM Sidebar
2. Challenge Library window opens
3. View all saved challenges
4. Click to load or present

### Managing Library

**Present Challenge:**
- Click challenge name
- Instantly presents to all players
- Or select participants first for targeted presentation

**Edit Challenge:**
- Click edit button (pencil icon)
- Modify in Challenge Builder
- Save changes

**Delete Challenge:**
- Click delete button (X)
- Confirms before deleting
- Permanent removal

### Challenge Metadata

Library shows:
- Challenge name
- Number of options
- Number of skills
- Creation date

## Presenting Challenges

### To All Players

1. Create or load challenge
2. Click "**Present Challenge**" or "**Present to All Players**"
3. All players receive challenge immediately
4. Challenge appears in their Player Sidebar

### To Selected Players

1. Add and select specific PCs in participant list
2. Create or load challenge
3. Present challenge
4. Only selected players receive it

### Multiple Active Challenges

- Can have multiple challenges active simultaneously
- Each appears separately in player view
- Track progress in Challenges tab
- Clear individually or all at once

### Updating Active Challenges

If challenge is saved to library:
1. Edit in Challenge Library
2. Click "**Update & Present**"
3. Active challenge updates for all players
4. Preserves roll history

## Player Experience

### Viewing Challenges

When GM presents challenge:
- Player Sidebar opens/updates
- Challenge name appears at top of the Challenges tab
- All options displayed below
- Each option shows available skills
- Players can **collapse or expand** each challenge by clicking its name — useful when multiple challenges are active

### Option Display

For each option, players see:
- Option description (if provided)
- Available skills
- DC values (unless secret)
- Proficiency requirements
- Lock status (if insufficient proficiency)

### Making Choices

Players:
1. Review all available options
2. Consider their character's skills
3. Discuss strategy with party
4. Click a skill to roll

### Locked Options

Options lock if:
- Player lacks required proficiency
- Shows "Insufficient Proficiency" message
- Can still see requirements
- Encourages specialization

### Rolling

1. Click skill name in chosen option
2. Character sheet roll dialog opens
3. Complete roll normally
4. GM sees result
5. GM narrates outcome

## Advanced Challenge Design

### Design Principles

**2-4 Options is Ideal:**
- 2 options: Simple choice
- 3-4 options: Strategic depth
- 5+ options: Analysis paralysis

**Varied Skill Types:**
- Mix physical, mental, social skills
- Ensures all character types can contribute
- Avoid all-Athletics or all-Charisma

**DC Balance:**
- Consider party level
- Use system DC tables as guide
- Higher DCs for specialized approaches

**Proficiency Requirements:**
- Use sparingly
- Rewards character specialization
- Consider party composition

### Challenge Categories

**Skill Challenge:**
- Multiple paths to success
- Various skill uses
- Example: "Navigate Wilderness" (Survival, Nature, Perception)

**Social Encounter:**
- Negotiation options
- Different social approaches
- Example: "Convince the King" (Persuasion, Intimidation, Deception, Performance)

**Environmental Hazard:**
- Survival/navigation
- Problem-solving
- Example: "Cross the Lava" (Athletics, Acrobatics, Arcana for magic bridge)

**Investigation:**
- Information gathering
- Multiple research methods
- Example: "Research the Artifact" (Investigation, Arcana, History, Library Lore)

### Multi-Stage Challenges

Create connected challenges:
1. Present first challenge (e.g., "Enter the Fort")
2. Based on results, present second challenge (e.g., "Find the Vault")
3. Clear first challenge
4. Continue narrative

Each challenge independent but narratively linked.

### Failure Handling

Challenges don't auto-resolve:
- Players roll, GM sees results
- GM narrates success/failure
- GM clears challenge when resolved
- Can allow retries with consequences

### Time Pressure

Create urgency:
- Announce limited time
- Clear challenge after deadline
- Narrative consequences for delay
- Use real-time timer outside StoryFrame

## Best Practices

### Preparation

- Pre-create common challenges in library
- Save templates for recurring situations
- Test challenges with different character types

### Presentation

- Describe challenge narratively first
- Then present the mechanical challenge
- Give players time to discuss
- Don't rush decision

### Balance

- Ensure all PCs have viable options
- Don't lock out character types
- Vary skill requirements across campaign
- Consider party composition

### Narrative Integration

- Challenge options should make sense in story
- DCs reflect difficulty narratively
- Results drive story forward
- Success/failure both interesting

## Troubleshooting

### Challenge Not Appearing for Players

- Verify participants are added (if targeted)
- Check Player Sidebar is open
- Ensure socketlib is enabled
- Try re-presenting

### Option Showing as Locked

- Check proficiency requirements
- Verify player character has required training
- Intended behavior for specialized options

### Duplicate Challenge Names

- Each active challenge needs unique name
- Clear previous challenge first
- Or rename new challenge

### Can't Edit Library Challenge

- Must be GM
- Try reloading challenge
- Check world permissions

## Related Features

- [Skill Checks](Skill-Checks) - Basic skill check requests
- [GM Guide](GM-Guide) - Complete GM documentation
- [Player Guide](Player-Guide) - Player perspective
- [PF2e Support](PF2e-Support) - Proficiency system details

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
