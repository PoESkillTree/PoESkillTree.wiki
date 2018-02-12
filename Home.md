PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

- The program now requires .NET 4.5.2 (or higher) instead of .NET 4.5
- Behind the scenes:
  - Use GGPK data for base items instead of relying on the Wiki API
  - Update Wiki API accesses for to use Cargo instead of Semantic MediaWiki API
  - Started implementing a new computation system, though this is not used anywhere in the program yet.

### Bug Fixes

- Update total available skill points (one more from a quest) for PoE 3.1.0
- Fix crash on importing Harbinger item parts
- Fix crash when trying to craft unique jewels
- Fix copy & pasting a build creating a copy that could be reverted to the copied build's name (#490)
- Fix auto-updater (from this release onwards to new ones) (#498)
- Fix master crafted flat armour being used instead of the innate defense of bases when crafting rare items (#495)