# Duplicating a UE5 Plugin

I searched how to rename a plugin, but did not find a good guild, so I made this one, if you find issues just submit a ticket. 

For my example, I will duplicate the ShootExplore plugin, for its Abilities, which include Inventory and Weapons.

1. Create a new project in the UE Launcher Lyra Starter Game, for this example, I will call it LyraBase, and launch it.
2. Create a Game Feature Content Only Plugin, for this example, I will call it AbilitiesCore, save all, and click on Registered
3. Open the ShooterExplorer plugin, right-click and copy on Dependencies->Plugins, and right-click paste them into AbilitiesCore->Dependencies->Plugins.
4. Make sure the plugin is in Register, and close it.
5. Click on the AbilitiesCore plugin folder, double-click on the AbilitiesCore file, and do the same for ShooterExlorer.
6. In ShooterExlorer under Game Feature->Asset Manager->Primary Assets to Scan, right-click and copy, then paste it to AbilitiesCore, save, and close. 
7. In ShooterExplorer highlight all the folders, right-click and pick migrate. 
8. Collapse all the folders from the top.
9. Uncheck Game, and ShooterCore, and make sure not to pick the ShooterExplorer Data Asset file. 
10. Pick the AbilitiesCore Content folder under Plugins: LyraBase\Plugins\GameFeatures\AbilitiesCore\Content.
11. Uncheck ShooterExplore, this will require a restart.

![Plugins](https://github.com/AM-Tower/Lyra-Base/blob/main/images/Plugins.png)

![Folders to Migrate](https://github.com/AM-Tower/Lyra-Base/blob/main/images/CD_Plugin_Content.png)

You now have a plugin based on ShooterExployer. 

This will work on any plugin you want to rename.

You will get a duplicate warning if you have the ShooterExployer plugin folder in the project.

If the Plugin has Source code, that will all need to be changed by hand.
