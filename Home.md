PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

- Behind the scenes:
  - Use GGPK data for base items instead of relying on the Wiki API
  - Update Wiki API accesses for to use Cargo instead of Semantic MediaWiki API

### Bug Fixes

- Update total available skill points (one more from a quest) for PoE 3.1.0
- Fix crash on importing Harbinger item parts
- Fix crash when trying to craft unique jewels
- Fix copy & pasting a build creating a copy that could be reverted to the copied build's name (#490)
- Fix auto-updater (from this release onwards to new ones) (#498)
- Fix master crafted flat armour being used instead of the innate defense of bases when crafting rare items (#495)