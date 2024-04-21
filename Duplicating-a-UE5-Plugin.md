# Duplicating a UE5 Plugin

For my example, I will duplicate the ShootExplore plugin, for its Abilities, which include Inventory.

* Create a new project in the UE Launcher Lyra Starter Game, for this example I will call it LyraBase, and launch it.
* Create a Game Feature Content Only Plugin, for this example, I will call it AbilitiesCore, save all, and click on Registered
* Uncheck ShooterExplore, this will require a restart, instead close the UE.
* Paste the code below at the top of the project LyraBase->Config->DefaultEngine.ini, and save.

```
[CoreRedirects]
;+PackageRedirects=(OldName="/ShooterExplorer/", NewName="/AbilitiesCore/", MatchSubstring=true)
```

* Move the Config folder in LyraBase->Plugins->GameFeatures->ShooterExplorer to LyraBase->Plugins->GameFeatures->AbilitiesCore
* Make a folder called 

