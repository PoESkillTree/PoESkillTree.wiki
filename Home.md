PoESkillTree - A Passive Skill Tree Planner for Path of Exile
============

## Changes since last release

### Alpha version of a new computation system ([Computation Alpha](https://github.com/PoESkillTree/PoESkillTree/milestone/3) milestone)

* You can switch to the computation results and configuration at the top right corner of the window.
* It supports most passives, items and skills that are not related to minions, item-inherent skills and socketed gem modifiers. There are a few skills and probably a lot of unique items outside those categories that are not yet supported, those will be supported over time.
* The UI is very basic and not user friendly for now, but most of the relevant result and configuration stats are there. It's also not integrated into the main UI.
* Calculations should be correct, barring bugs. Minor differences to Path of Building are caused by rounding differences. Stats that depend on correct rounding, e.g. mana cost and reservation, are not necessarily correct.

### General

* The equipment UI now supports flasks. They can be crafted, imported and equipped like other gear. They can also be individually enabled/disabled for computation (see above). (#518)
* Improved the socketed gems UI. It is now based on item slots instead of items and doesn't limit the amount of sockets. You can also enable/disable individual gems. (#519)
* The tree can now be properly navigated with only mouse, only touch, only mousepad, or stylus + keyboard (for zoom). (#79)
  - MultiTouch events (dragging, pinching) are now supported!
  - Skill tree zoom can now be reset with the TwoFingerTap gesture.
  - Fixed theoretical possibility of getting stuck at highest zoom.
* The tree can now be zoomed by dragging while holding right click (#516)

### Bug fixes