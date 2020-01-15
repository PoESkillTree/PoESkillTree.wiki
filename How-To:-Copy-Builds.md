## Copying builds from a version 2.4.0 or higher release

First, find your old version's build folder: *Edit -> Open build directory* or *Edit -> Options -> Build Save Path*

Then, either copy the folder to another place and set that new location as your new version's build folder, or change your new version's build folder to this one (builds may not be useable with your old version again in this case).

## Copying builds from a release lower than version 2.4.0

If you ever need to copy your builds and you used the normal installer then follow the steps below:

### Normal Install:
1. Open Start Menu and type `run`
2. Open `run` and type `%appdata%`
3. Find the folder that is named `PoESkillTree - Ascendancy` or something similar
4. Copy PersistentData.xml (this is your build file) 
5. Paste this file in the new AppData folder `PoESkillTree - Atlas of Worlds`

### Portable Install:
1. Find the folder where you run PoESkillTree.exe from
2. Copy PersistentData.xml 