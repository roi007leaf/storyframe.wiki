# Pathfinder 2e Support

StoryFrame's features and behavior in Pathfinder Second Edition.

## Overview

StoryFrame fully supports PF2e with system-specific features including proficiency levels, actions, and lore skills.

## Supported Skills

### Standard Skills

All 17 standard PF2e skills:

**Physical:**
- Acrobatics
- Athletics

**Mental:**
- Arcana
- Crafting
- Medicine
- Nature
- Occultism
- Religion
- Society

**Social:**
- Deception
- Diplomacy
- Intimidation
- Performance

**Utility:**
- Stealth
- Survival
- Thievery

**Universal:**
- Perception (technically not a skill, but used like one)

### Lore Skills

StoryFrame supports custom lore skills:
- Enter lore name in Challenge Builder
- Example: "Academia Lore", "Warfare Lore", "Underworld Lore"
- Players with matching lore can use it

### Actions

Many skills have associated actions:
- **Deception**: Lie, Feint, Impersonate, Create a Diversion
- **Athletics**: Climb, Force Open, Grapple, High Jump, Long Jump, Shove, Swim, Trip, Disarm
- **Stealth**: Hide, Sneak
- And more...

Select specific action or generic skill use when requesting checks.

## Proficiency System

### Proficiency Ranks

PF2e uses five proficiency levels:

| Rank | Bonus | Description |
|------|-------|-------------|
| **Untrained** | +0 | No training |
| **Trained** | +Level+2 | Basic competence |
| **Expert** | +Level+4 | Professional skill |
| **Master** | +Level+6 | World-class expertise |
| **Legendary** | +Level+8 | Mythic ability |

### StoryFrame Usage

**Challenge System:**
- Set minimum proficiency per option/skill
- Players without requirement see locked option
- Encourages specialization

**Skill Checks:**
- StoryFrame detects player proficiency
- Warns if player untrained (when that matters)
- Respects action restrictions (some require training)

### Untrained Actions

Some skills allow untrained use:
- Perception (always)
- Athletics (most actions)
- Stealth (Hide, Sneak)
- etc.

Others require training:
- Medicine (Treat Wounds requires Trained)
- Crafting (most actions)
- Lore (always requires Trained)

StoryFrame validates when possible.

## Skill Organization

Skills grouped by category:

**Physical:**
- Acrobatics
- Athletics
- Stealth
- Thievery

**Magical:**
- Arcana
- Nature
- Occultism
- Religion

**Social:**
- Deception
- Diplomacy
- Intimidation
- Performance

**Utility:**
- Crafting
- Medicine
- Perception
- Society
- Survival

## Quick Skill Buttons

Default quick skills for PF2e:
1. Perception
2. Deception
3. Diplomacy
4. Intimidation
5. Stealth
6. Performance

Customize via gear icon in GM Sidebar.

## DC Tables

### Standard Difficulties

PF2e difficulty buttons based on party level:

| Difficulty | Formula | Description |
|------------|---------|-------------|
| **Trivial** | Level - 6 | Below party capability |
| **Low** | Level - 2 | Easy for party |
| **Low-Medium** | Level | Moderate challenge |
| **Standard** | Level + 2 | Expected difficulty |
| **Medium-High** | Level + 3 | Tough challenge |
| **High** | Level + 5 | Difficult |
| **Extreme** | Level + 8 | Very difficult |

Click button for automatic DC calculation based on average party level.

### Core Rulebook DCs

Simple DC table (p. 503):

| Level | DC |
|-------|-----|
| 0 | 14 |
| 1 | 15 |
| 2 | 16 |
| 3 | 18 |
| 4 | 19 |
| 5 | 20 |
| 10 | 27 |
| 15 | 34 |
| 20 | 40 |

### Adjustments

Core Rulebook suggests:
- -2 for easier
- -5 for much easier
- +2 for harder
- +5 for much harder

Create DC presets for your common adjustments.

## Challenge System

### Proficiency Requirements

Set minimum proficiency per skill option:

**Example Challenge: "Research Ancient Tome"**

**Option 1: Scholarly Analysis**
- Arcana DC 20 (Requires: Expert)
- Academia Lore DC 18 (Requires: Trained)

**Option 2: Magical Divination**
- Occultism DC 22 (Requires: Master)

**Option 3: Trial and Error**
- Arcana DC 25 (Requires: Trained)

Players without proficiency see locked options.

### Actions in Challenges

Specify actions for flavor:

**Option: "Sneak Past Guards"**
- Stealth (Sneak) DC 18
- vs. Stealth DC 18 (generic)

Mechanical effect same, but adds clarity.

### Lore Skills

Custom lores expand options:

**Challenge: "Navigate the Dungeon"**

**Option: Use Architecture Knowledge**
- Architecture Lore DC 16
- Engineering Lore DC 18

Only players with these lores see them as options.

## Integration with PF2e System

### Character Sheets

Works with PF2e system character sheet:
- Roll requests open sheet dialogs
- Proficiency automatically applied
- Actions available based on training

### Actor Data

Pulls from actor:
- Skill proficiencies and bonuses
- Lore skills
- Action availability
- Names and portraits

### Roll Behavior

Uses PF2e system's roll handling:
- Degree of success calculated automatically
- Secret rolls for GM-only results
- Results to chat with degrees

## Degree of Success

PF2e uses four degrees:
1. **Critical Success**: Beat DC by 10+
2. **Success**: Meet or beat DC
3. **Failure**: Miss DC
4. **Critical Failure**: Miss by 10+

Natural 20 improves degree by one, Natural 1 worsens by one.

StoryFrame displays roll results; PF2e system handles degree calculation.

## Best Practices

### DC Setting

**By Level:**
- Level 1: Standard DC 15, Hard DC 18
- Level 5: Standard DC 20, Hard DC 25
- Level 10: Standard DC 27, Hard DC 32
- Level 15: Standard DC 34, Hard DC 39
- Level 20: Standard DC 40, Hard DC 45

**Use System Tables:**
- Click difficulty buttons
- System calculates based on party level
- Consistent with Core Rulebook

### Proficiency Requirements

**When to Use:**
- Trained: For specialized knowledge/actions
- Expert: For professional-level tasks
- Master: For renowned expertise
- Legendary: For mythical feats

**When Not to Use:**
- Don't lock out entire party
- Ensure at least 1-2 options available to everyone
- Untrained attempts rarely interesting

### Secret Checks

Perfect for:
- Perception (Core Rulebook recommends secret)
- Sense Motive (Perception to detect lies)
- Recall Knowledge (sometimes)
- Stealth (enemies detecting you)

### Recall Knowledge

Common pattern:
- Request skill check (Arcana, Nature, etc.)
- DC based on creature level
- Use secret if players shouldn't know if they failed
- Success reveals creature information

## System-Specific Features

### Assurance

Players with Assurance feat:
- Take 10 + proficiency
- Can't fail, can't critically succeed
- StoryFrame doesn't automate this
- Players declare when rolling

### Skill Actions

Multi-action activities:
- Most skill checks are 1 action
- Some are 2+ actions (Treat Wounds, Climb, etc.)
- StoryFrame shows action in label
- Doesn't enforce action economy (GM tracks)

### Hero Points

PF2e has hero points for rerolls:
- Players can spend after rolling
- StoryFrame doesn't manage hero points
- Use PF2e system's tracking

## Troubleshooting

### Skill Not Available

- Check proficiency (some require Trained)
- Verify action exists in PF2e system
- Use generic skill check if action specific not working

### Lore Not Working

- Enter lore name exactly as on sheet
- Case-sensitive
- Include "Lore" in name: "Academia Lore", not "Academia"

### Proficiency Lock Not Showing

- Verify minimum proficiency set in Challenge Builder
- Check player's character sheet proficiency
- Feature only works in Challenges, not basic checks

### Wrong DC from Table

- Verify party level set correctly
- Check average level calculation
- Use manual DC if tables don't fit your game

## Related Features

- [Skill Checks](Skill-Checks) - General skill check guide
- [Challenge System](Challenge-System) - Creating challenges
- [GM Guide](GM-Guide) - Complete GM documentation

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
