Move mod folder to convenient location. 
NOTE for Windows store: The Windows store version can only load mods placed next to 'ModManifest.txt'
NOTE for Steam Deck:	Mods can only be loaded from the internal storage, placing mods on an SD card will not work

To activate mod: 
	Edit ModManifest.txt 
	- (Steam) 		C:\Users\*username*\AppData\Local\Halo Wars
	
	- (Windows Store)	C:\Users\*username*\AppData\Local\Packages\Microsoft.BulldogThreshold_8wekyb3d8bbwe\LocalState
	
	- (Steam Deck)		/home/deck/.local/share/Steam/steamapps/compatdata/459220/pfx/drive_c/users/steamuser/AppData/Local/Halo Wars
	
	- (Proton on Linux)	*steamapps directory*/compatdata/459220/pfx/drive_c/users/steamuser/AppData/Local/Halo Wars

	If ModManifest.txt does not exist create it
	In ModManifest.txt add the path to the root mod directory eg. C:\mods\ai_difficulty_tweaks\ DO NOT set the path to any of the mod subfolders as this will not work
	
	Once this is done, save the file and the mod should load on launch.
	If you wish to disable the mod you can add a semi-colon ';' in front of the path
	To activate multiple mods add each path on a separate line inside of ModManifest.txt