# D&D 5e Support

StoryFrame's features and behavior in Dungeons & Dragons 5th Edition.

## Overview

StoryFrame fully supports D&D 5e with system-specific features for skills, abilities, and DC calculations.

## Supported Skills

### Standard Skills

All 18 standard D&D 5e skills:

**Strength-Based:**
- Athletics

**Dexterity-Based:**
- Acrobatics
- Sleight of Hand
- Stealth

**Intelligence-Based:**
- Arcana
- History
- Investigation
- Nature
- Religion

**Wisdom-Based:**
- Animal Handling
- Insight
- Medicine
- Perception
- Survival

**Charisma-Based:**
- Deception
- Intimidation
- Performance
- Persuasion

### Ability Saves

StoryFrame supports ability saving throws:
- Strength Save
- Dexterity Save
- Constitution Save
- Intelligence Save
- Wisdom Save
- Charisma Save

Request saves like any skill check.

## Skill Organization

Skills grouped by ability score in UI:
- **Strength**: Athletics
- **Dexterity**: Acrobatics, Sleight of Hand, Stealth
- **Intelligence**: Arcana, History, Investigation, Nature, Religion
- **Wisdom**: Animal Handling, Insight, Medicine, Perception, Survival
- **Charisma**: Deception, Intimidation, Performance, Persuasion

Also available by category:
- **Physical**: Athletics, Acrobatics, Sleight of Hand, Stealth
- **Magical**: Arcana, Religion, Nature
- **Social**: Deception, Intimidation, Performance, Persuasion
- **Utility**: Investigation, Perception, Insight, Medicine, Survival, Animal Handling, History

## Quick Skill Buttons

Default quick skills for D&D 5e:
1. Perception
2. Insight
3. Stealth
4. Persuasion
5. Investigation
6. Athletics

Customize via gear icon in GM Sidebar skills section.

## DC Tables

### Standard Difficulties

D&D 5e difficulty buttons in GM Sidebar:

| Difficulty | DC | When to Use |
|------------|-----|-------------|
| **Very Easy** | 5 | Almost always succeeds, minor obstacles |
| **Easy** | 10 | Most competent characters succeed |
| **Medium** | 15 | 50/50 for average character |
| **Hard** | 20 | Challenging for experienced characters |
| **Very Hard** | 25 | Difficult even for experts |
| **Nearly Impossible** | 30 | Legendary difficulty |

Click button to set DC automatically.

### DMG Guidelines

Based on DMG p. 238:
- Easy: 5-10
- Moderate: 10-15
- Hard: 15-20
- Very Hard: 20-25
- Nearly Impossible: 25-30

### Custom DCs

Set any DC 1-60 via input field or DC presets.

## Proficiency System

### Basic Implementation

D&D 5e uses proficiency bonus system:
- **Not Proficient**: No bonus
- **Proficient**: Add proficiency bonus
- **Expertise**: Double proficiency bonus

### StoryFrame Usage

- Checks if character has skill proficiency
- Warns GM if player missing skill
- Proficiency requirements for challenge options are **not enforced** for D&D 5e (they are available for PF2e only)

## Challenge System

### Creating Challenges

Challenges work the standard way:
- Add options with skill choices
- Set DCs per skill
- Note: Per-option proficiency requirements are a PF2e-only feature; D&D 5e challenges let all players attempt all options

### Example Challenge

**Infiltrate the Manor:**

**Option 1: Climb the Wall**
- Athletics DC 15

**Option 2: Pick the Lock**
- Sleight of Hand DC 18
- Investigation DC 15 (find weakness)

**Option 3: Bluff Past Guards**
- Deception DC 16
- Persuasion DC 14

## Tool Proficiencies

Currently not supported in StoryFrame. Use ability checks or skill checks instead.

**Workaround:**
- Request relevant ability check
- Players apply tool proficiency manually
- Example: "Dexterity check to pick lock" (players add Thieves' Tools if proficient)

## Passive Checks

### Passive Perception

Common use case:
- Set DC preset: "Passive 10", "Passive 15", etc.
- Or calculate: 10 + player's Perception modifier
- Use secret rolls

### Other Passive Checks

Any skill can be passive:
- Passive Investigation
- Passive Insight
- Calculate: 10 + modifier

## Integration with D&D 5e System

### Character Sheets

StoryFrame works with:
- Standard 5e character sheet
- Tidy5e sheet
- Most custom sheets

Roll requests open sheet's standard roll dialog.

### Actor Data

Pulls from actor:
- Skill bonuses
- Proficiencies
- Names and portraits

### Roll Behavior

Uses system's native roll handling:
- Advantage/disadvantage via roll dialog
- Modifiers applied normally
- Results to chat as usual

## Best Practices

### Skill Checks

**Common DCs by Level:**
- Tier 1 (1-4): Easy 10, Medium 13, Hard 16
- Tier 2 (5-10): Easy 13, Medium 15, Hard 18
- Tier 3 (11-16): Easy 15, Medium 18, Hard 21
- Tier 4 (17-20): Easy 18, Medium 21, Hard 24

**Advantage/Disadvantage:**
- Set base DC
- Players apply advantage via roll dialog
- GM guidance on when it applies

### Secret Rolls

Perfect for:
- Passive Perception
- Insight (detecting lies)
- Investigation (finding clues)
- Stealth (sneaking past enemies)

### Group Checks

DMG p. 175:
- At least half must succeed
- Use "Select All" in StoryFrame
- Request check from all
- Evaluate based on results

## System-Specific Notes

### Skills vs Abilities

In D&D 5e:
- Skills add ability modifier + proficiency (if proficient)
- Ability checks add ability modifier only
- StoryFrame handles both

### Bounded Accuracy

DCs stay relatively low:
- Avoid DCs above 25 (near impossible)
- Most checks DC 10-20
- DC 30 reserved for legendary tasks

### Critical Success/Failure

Not standard in 5e skill checks:
- Natural 20/1 don't auto-succeed/fail
- Foundry might have optional rules
- StoryFrame doesn't enforce either way

## Troubleshooting

### Skill Not Found

- Check skill name matches exactly
- Use StoryFrame's skill buttons (system-aware)
- Custom skills not supported (yet)

### Wrong Modifier Applied

- Verify character sheet is correct
- Check proficiency is set
- StoryFrame uses sheet's data

### Saves vs Skills

Make sure you're requesting correct type:
- Skills: Perception, Athletics, etc.
- Saves: Strength Save, Wisdom Save, etc.

## Related Features

- [Skill Checks](Skill-Checks) - General skill check guide
- [Challenge System](Challenge-System) - Creating challenges
- [GM Guide](GM-Guide) - Complete GM documentation

## Need Help?

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Report an issue](https://github.com/roi007leaf/storyframe/issues)
