# Troubleshooting

Solutions to common issues with StoryFrame.

## Installation Issues

### Module Not Appearing in List

**Symptoms:** StoryFrame doesn't show in module browser or installed modules.

**Solutions:**
1. Verify FoundryVTT version is v13 or higher
2. Refresh module list
3. Check manifest URL is correct
4. Restart FoundryVTT
5. Check logs (F12 console) for errors

### Module Won't Enable

**Symptoms:** Checkbox won't stay checked, errors when enabling.

**Solutions:**
1. Enable **socketlib** first (required dependency)
2. Verify game system is dnd5e or pf2e
3. Check F12 console for specific errors
4. Update to latest StoryFrame version
5. Disable conflicting modules temporarily

### socketlib Missing

**Symptoms:** Error about socketlib not found.

**Solutions:**
1. Install socketlib from module browser
2. Enable socketlib before StoryFrame
3. Restart world after enabling both

## GM Sidebar Issues

### Sidebar Not Appearing

**Symptoms:** Toggle button doesn't open sidebar.

**Solutions:**
1. Ensure module is enabled
2. Check journal is open (sidebar attaches to journals)
3. Try different journal
4. Refresh page (F5)
5. Check console for errors

### Sidebar Disappears After Journal Close

**Expected Behavior:** Sidebar closes with journal.

**Workaround:**
- Keep a journal open
- Sidebar designed to attach to journals
- Future: standalone mode planned

### Can't Drag Actors to Sidebar

**Symptoms:** Drag and drop not working.

**Solutions:**
1. Ensure dropping on correct section (NPCs or PCs)
2. Try clicking journal actor instead
3. Check actor exists and isn't deleted
4. Refresh sidebar

### Buttons Not Responding

**Symptoms:** Clicking buttons does nothing.

**Solutions:**
1. Check console for JavaScript errors
2. Disable other modules (test conflicts)
3. Refresh page
4. Update StoryFrame to latest version

## Speaker Management Issues

### Speakers Not Syncing to Players

**Symptoms:** Players don't see speakers GM adds.

**Solutions:**
1. Verify socketlib is enabled
2. Check players have Player Viewer open (should auto-open)
3. Ask players to refresh
4. Check network connectivity
5. Verify both clients on same scene

### Images Not Loading

**Symptoms:** Broken image icons or missing portraits.

**Solutions:**
1. Check image path is correct
2. Verify file permissions (readable by all)
3. Use full URL for external images
4. Try different image format (PNG, JPG, WebP)
5. Check image exists in specified location

### Speaker Wheel Not Working

**Symptoms:** Wheel doesn't appear when keybind pressed.

**Solutions:**
1. Configure keybind in FoundryVTT settings
2. Must **hold** key (not tap)
3. At least one speaker must be added
4. Try different keybind
5. Check for conflicts with other keybinds

### "Actor Deleted" Showing

**Expected Behavior:** Actor was deleted from world.

**Solutions:**
1. Remove speaker manually
2. Re-add with current actor
3. Or keep as speaker with placeholder image
4. Update saved scenes if affected

### Speaker Name Not Visible to Players

**Symptoms:** Speaker portrait shows but name is missing.

**Expected Behavior:** Name visibility may have been toggled off deliberately.

**Solutions:**
1. In the GM Sidebar, hover the speaker portrait
2. Look for the name visibility toggle (eye icon)
3. Click it to restore name visibility
4. This toggle is per-speaker and persists with the scene state

## Skill Check Issues

### Players Not Receiving Requests

**Symptoms:** Player sidebar doesn't show pending roll.

**Solutions:**
1. Verify player is selected (checkbox) in GM Sidebar
2. Check player is online (not greyed out)
3. Ensure socketlib enabled on both ends
4. Verify player has the skill (GM sees warnings)
5. Check player's Player Sidebar is functional

### Wrong Skill Names

**Symptoms:** Skill not recognized, wrong skill requested.

**Solutions:**
1. Use skill buttons (system-aware)
2. Check skill name matches system exactly
3. PF2e: Case-sensitive action names
4. D&D 5e: Distinguish skills from saves

### DC Not Applied

**Symptoms:** Players don't see DC, or wrong DC shown.

**Solutions:**
1. Set DC before clicking skill button
2. Check DC input field shows value
3. Secret rolls hide DC (expected)
4. Verify DC is in valid range (1-60)

### Roll Request Won't Clear

**Symptoms:** Request stays in player sidebar after rolling.

**Solutions:**
1. Ensure player completed the roll
2. Check roll went to chat
3. Try canceling and resending request
4. Blind/secret rolls may not clear automatically (PF2e system issue)
5. Player can manually refresh

## Challenge System Issues

### Challenge Not Appearing for Players

**Symptoms:** Players don't see presented challenge.

**Solutions:**
1. Check participants are added (if targeted)
2. Verify socketlib enabled
3. Check Player Sidebar is open
4. Ask players to refresh
5. Try re-presenting challenge

### Options Showing as Locked

**Expected Behavior:** Player lacks required proficiency.

**Solutions:**
- Check proficiency requirements set correctly
- Verify player's character sheet
- Intended to limit access based on training
- Provide untrained option if needed

### Can't Create Challenge

**Symptoms:** Create button doesn't work, validation errors.

**Solutions:**
1. Enter challenge name (required)
2. Add at least one option
3. Each option needs at least one skill
4. Check DC values are valid (1-60)
5. Check console for specific validation errors

### Challenge Library Not Saving

**Symptoms:** Saved challenges don't appear in library.

**Solutions:**
1. Check "Save to library" box was checked
2. Verify world permissions (GM only)
3. Check world storage isn't corrupted
4. Try creating simple test challenge
5. Check settings.db for corruption

## Player Viewer Issues

### Viewer Won't Open

**Symptoms:** Player clicks button but nothing happens.

**Solutions:**
1. Verify module is enabled
2. Check socketlib is enabled
3. Refresh page
4. Check console for errors
5. Ask GM to send test content

### Viewer Opens Then Immediately Closes

**Expected Behavior:** Closes when no content available.

**Solutions:**
- GM needs to add speakers or send checks
- Viewer auto-manages visibility
- Manual open stays until manually closed
- Auto-open closes when content cleared

### Layout Won't Change

**Symptoms:** Layout toggle doesn't work.

**Solutions:**
1. Click layout toggle button
2. Check saved layout setting
3. Try different layouts
4. Refresh if stuck
5. Clear browser cache

### Content Not Updating

**Symptoms:** Old speakers showing, new ones missing.

**Solutions:**
1. Check network connection
2. Verify socketlib enabled
3. Refresh page (F5)
4. Ask GM to resend content
5. Check console for socket errors

## Scene Management Issues

### Scene Won't Save

**Symptoms:** Save button doesn't work, error shown.

**Solutions:**
1. Enter scene name (required)
2. Add at least one speaker
3. Check world storage permissions
4. Verify not hitting storage limits (unlikely)
5. Check console for specific errors

### Scenes Won't Load

**Symptoms:** Click scene name but nothing happens.

**Solutions:**
1. Check speakers still exist (not deleted actors)
2. Verify scene isn't corrupted
3. Try creating new test scene
4. Check saved scenes in settings.db
5. Re-create scene if corrupted

### Scene Editor Won't Open

**Symptoms:** Manage Scenes button doesn't work.

**Solutions:**
1. Verify you're GM
2. Check module is enabled
3. Refresh page
4. Check console for errors
5. Try from different journal

## Performance Issues

### Laggy UI

**Symptoms:** Sidebar slow, buttons delayed.

**Solutions:**
1. Reduce number of speakers (10+ can slow)
2. Optimize images (smaller file sizes)
3. Disable unnecessary modules
4. Check Foundry performance overall
5. Close unused applications

### High Memory Usage

**Symptoms:** Browser tab using lots of RAM.

**Solutions:**
1. Refresh page periodically
2. Clear old speakers when not needed
3. Cancel pending rolls when irrelevant
4. Close Player Viewer when not in use
5. Check for memory leaks (report if found)

### Socket Delays

**Symptoms:** Players see updates slowly.

**Solutions:**
1. Check network latency
2. Verify server performance
3. Test with fewer modules
4. Check socketlib version is latest
5. Consider server location/hosting

## General Debugging

### Check Console

Most issues show errors in console:
1. Press **F12** in browser
2. Click **Console** tab
3. Look for red errors
4. Note errors mentioning "storyframe" or "socketlib"
5. Include in bug reports

### Test with Minimal Modules

Isolate conflicts:
1. Disable all modules except StoryFrame and socketlib
2. Test if issue persists
3. Re-enable modules one by one
4. Identify conflicting module
5. Report compatibility issue

### Verify Versions

Check versions are compatible:
- **FoundryVTT**: v13+
- **StoryFrame**: Latest version
- **socketlib**: Latest version
- **Game System**: dnd5e or pf2e, recent version

### Clear Cache

Sometimes browser cache causes issues:
1. Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)
2. Clear browser cache for site
3. Close and reopen browser
4. Test in incognito/private mode

## Still Having Issues?

If problems persist:

1. **Check FAQ**: [FAQ](FAQ) - Common questions answered
2. **Search Issues**: [GitHub Issues](https://github.com/roi007leaf/storyframe/issues) - Known issues
3. **Report Bug**: [New Issue](https://github.com/roi007leaf/storyframe/issues/new) - Provide:
   - FoundryVTT version
   - StoryFrame version
   - Game system and version
   - Console errors (F12)
   - Steps to reproduce
   - Other active modules

## Related Pages

- [Installation](Installation) - Setup guide
- [FAQ](FAQ) - Frequently asked questions
- [GM Guide](GM-Guide) - Complete documentation
- [Player Guide](Player-Guide) - Player documentation

## Quick Fixes Summary

| Issue | Quick Fix |
|-------|-----------|
| Module not working | Enable socketlib |
| Sidebar not appearing | Open a journal first |
| Players not seeing updates | Check socketlib enabled |
| Speakers not syncing | Verify network connection |
| Speaker name missing for players | Check name visibility toggle (eye icon) on portrait |
| Roll requests not arriving | Check player is selected and online |
| Images not loading | Verify file path and permissions |
| Speaker Wheel not working | Hold keybind, don't tap |
| Wheel shows scenes instead of speakers | Expected — select a scene to see its speakers |
| Challenge not presenting | Add participants first |
| Skill buttons in wrong order | Drag buttons to reorder; drag category headers to reorder categories |
| Performance issues | Reduce number of speakers |
| Any weird behavior | Refresh page (F5) |
