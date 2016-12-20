PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

### Features and Changes
* Ctrl+F sets focus and selects all text  in the searchbox. (@spaceogre)
* Cut/Copy/Paste build context menu entries and keyboard shortcuts additionally work with the actual clipboard. Builds are stored in the clipboard as XML text. (@brather1ng)
  * This can be used for build sharing: Copy a build from the program and paste the text somewhere online. Others can then paste that text into the program.
  * Added menu entries for exporting the current build to the clipboard and importing a new current build from the clipboard.
* Added Import Items/Stash buttons to equipment tab. (@brather1ng)

### Bug fixes

* Fixed dexterity counting towards the "#% increased Evasion Rating" tree generator pseudo attribute when Iron Reflex is skilled. (@brather1ng)
* Fixed build folder expanded/collapsed state not being saved often enough. (@brather1ng)
* Fixed portable installations not using relative build save paths and therefore not really being portable. (@brather1ng)
* Fixed attribute filter not being reapplied when cleared while Regex is enabled. (@brather1ng)
