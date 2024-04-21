# Duplicating a UE5 Plugin

I searched how to rename a plugin, but did not find a good guild, so I made this one, if you find issues just submit a ticket. 

For my example, I will duplicate the ShootExplore plugin, for its Abilities, which include Inventory and Weapons.

* Create a new project in the UE Launcher Lyra Starter Game, for this example I will call it LyraBase, and launch it.
* Create a Game Feature Content Only Plugin, for this example, I will call it AbilitiesCore, save all, and click on Registered
* Open the ShooterExplorer plugin, right-click on Dependencies->Plugins, and right-click paste them into AbilitiesCore->Dependencies->Plugins.
* Make sure the plugin is in Register, and close it.
* Click on the AbilitiesCore plugin folder, double-click on the AbilitiesCore file, and do the same for ShooterExlorer.
* In ShooterExlorer under Game Feature->Asset Manager->Primary Assets to Scan, right-click and copy, then paste it to AbilitiesCore, save, and close. 
* Uncheck ShooterExplore, this will require a restart, instead close the UE project.
* Paste the code below at the top of the project LyraBase->Config->DefaultEngine.ini, save it, and leave it open for later steps.

```
[CoreRedirects]
+PackageRedirects=(OldName="/ShooterExplorer/", NewName="/AbilitiesCore/", MatchSubstring=true)
```

Using your File Manager:

* Move the Config folder in LyraBase->Plugins->GameFeatures->ShooterExplorer to LyraBase->Plugins->GameFeatures->AbilitiesCore
* Move all the folders (Exclude file ShooterExplorer.uasset) in LyraBase->Plugins->GameFeatures->ShooterExplorer->Content to LyraBase->Plugins->GameFeatures->AbilitiesCore->Content.
* Delete the LyraBase->Plugins->GameFeatures->ShooterExplorerfolder, this folder will cause duplicates.
* Click on the Plugin AbilitiesCore in the Content Browser in UE, right-click, and click on Fix up Redirectors.
* Ensure the plugin is working, you might have a few broken links if you missed a step above.
* Create a New UE Lyra project, call it Temp, and open it.
* Create a plugin called AbilitiesCore, save, click on Registered, and close.
* Start the LyraBase Application, and under Plugins click on AbilitiesCore. 
* Right-click and click on migrate, collapse the items, uncheck Game and ShooterCore. 
* Migrate to the plugin folder Temp->Plugins->GameFeatures->AbilitiesCore->Content, overwrite all, and close.

Using your File Manager:

* Delete the plugin folder LyraBase->Plugins->GameFeatures->AbilitiesCore. 
* Copy the AbilitiesCore folder from temp to LyraBase->Plugins->GameFeatures, it is the one we migrated.
* Comment out the code we pasted into LyraBase->Config->DefaultEngine.ini, or delete the line.

```
[CoreRedirects]
;+PackageRedirects=(OldName="/ShooterExplorer/", NewName="/AbilitiesCore/", MatchSubstring=true)
```

* Open the Project.
* Click on the Plugin AbilitiesCore in the Content Browser in UE, right-click, and click on Fix up Redirectors.

You now have a plugin based on ShooterExployer, but this will work on any plugin you want to rename.

If you have the ShooterExployer plugin folder in the project, you will get a duplicate warning.

If the Plugin has Source code, that will all need to be changed by hand.
