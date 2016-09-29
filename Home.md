PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

### Features and Changes

- Builds are now organized in a folder structure as separate files. They can be shared and are organized hierarchically in folders. For more information, see [#362](https://github.com/EmmittJ/PoESkillTree/pull/362). (@brather1ng)
- Tagged nodes and Tree Generator settings are saved as part of the current build. (@brather1ng)
- Added new Atlas of Worlds base items.
- Added ascendancy class icons. (@SpaceOgre)
- It is now possible to filter builds by ascendancy class. (@SpaceOgre)
- The "Filter:" text have been replaced by an icon to save space. (@SpaceOgre)
- Fading animation for dialogs have been removed. (@SpaceOgre)
- Builds, settings and other persistent data can optionally be removed when uninstalling. (@brather1ng)
- Improvements to the Skill Tree Generator UI: (@brather1ng)
  - The old "Skill Tagged Nodes" menu entry is now in the generator window as a new tab with an explanation text.
  - Both tabs ("Tagged Nodes" and "Advanced") have their own settings and can be directly executed through new menu entries and keyboard shortcuts.
  - Removed "only search in current tree" and "current tree as initial solution" settings.
  - Moved the "Nodes" submenu to the top level.
  - Improved the general UI of the Skill Tree Generator window.
- Add Ctrl++ and Ctrl+- as valid hotkeys for zooming in/out (@EmmittJ) 

### Bug fixes

- Fixed help windows stating settings are under wrong menu entry. (@SpaceOgre)
- Fixed attribute grouping for "Damage with Weapons Penetrate...". (@SpaceOgre)
- Fixed "Evasion Rating" of crafted items incorrectly being labeled "Evasion". (@brather1ng)
- Fixed crafted items with movement speed penalty having it listed two times. (@brather1ng)
- Fixed about window hiding information with small program window heights. (@brather1ng)
- Fixed cases where the tree generator window could not be opened again. (@brather1ng)
- Fixed base items without properties missing their implicits (jewellery and quivers). (@brather1ng)
- Fixed menu shortcut not shown for "Copy PoEUrl link to Clipboard". (@SpaceOgre)
- Fixed that turning on then off skill tree comparison still compares the tree. (@SpaceOgre)
- Fixed some " while holding a Shield" and " while Dual Wielding or holding a Shield" mods not being applied. (@brather1ng)
- Fixed Juggernaut ascendancy passive "Unbreakable" not applying its double armour effect. (@brather1ng)
- Fixed a crash when items with the mod "#% increased Accuracy Rating per Frenzy Charge" are imported. (@brather1ng)
- Fixed an issue where Energy Shield Recharge Rate and Delay weren't calculated correctly
- Fixed an issue where #% of Life Regenerated per second wasn't being used in the Character Sheet calculation

