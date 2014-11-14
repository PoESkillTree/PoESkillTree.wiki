PoESkillTree - An Unofficial Offline Skilltree Calc
============

###Change Log:
* 2014-11-12 - v2.0.1
  * General
	* Fixed UpdateDB now uses .NET 4.0 instead of .NET 4.5
	* Right Clicking anywhere on tree or in the black space around with center and reset zoom
	* Other fixes in code 
  * Tree Fixes
	* Attributes like #% increased Evasion and Armour are now seperated
	* Tree Ratio now fixed to correct 'ovalness'
	* Energy Shield from Int is now correctly added to 'increased Energy Shield'
  * Character Calculator
	* Fixed a possible crash due to Critical Strike on gear
	* Fixed crash that occurred when level range was outside 1 and 100
* 2014-11-09 - v2.0.0
  * GUI Updates
    * Class Icon in saved builds list
	* Menubar added
	  * Some old functionality have been moved here
	  * Links, hotkeys etc
	  * Possible to redownload skill tree assets from within the program
	* Lots of tweeks to overall layout
	* Possible to choose accent color
  * Builds are now saved in PersistentData.xml
    * Your old saves will be migrated on first launch after update
	* Item data are now stored per saved character
	* Right click to change name, note, remove item data etc
  * Character Defence & Offence calculator
    * The programs calculates your stats (based on level, items and gems)
	* Includes DPS, Cast per sec, Crit etc
	* Resistances, armour, evasion, energy shield etc
	* Works with keystones
	* Uses Items.xml
	  * Can be updated with UpdateDB.exe, fetches data from wiki.
  * Fixes to character base values (life etc) 
* 2014-08-27
  * Added: Theme chooser (Light or Dark)
* 2014-08-25
  * Total Attributes column is now able to be read
  * RegEx search now updates on check
* 2014-08-24
  * Added ToolTip (Note System) support to builds menu (Right Click)
  * Data pulling on start up fixed (SpaceOgre)
* 2014-08-21
  * Starting change log
