PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

### General

### Bug fixes

- Fix check for updates in portable installations silently running the installer in non-portable mode. The biggest effect is that data (like updated skill trees) was installed into the user's AppData folder, which is not used for portable installations.
- Fix moving child windows (the skill tree generator window) outside of the main window, making them invisible (#461).
