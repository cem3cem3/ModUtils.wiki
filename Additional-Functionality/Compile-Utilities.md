Dll mods are great for having an easy way of installing them, since all that users need to do is to place them into the mods folder. However, they have a big downside: they cannot be edited. 

In vanilla Eco though, the game provides an interesting way of configuring its own items: The use of uncompiled `.cs` files.

This functionality however, is locked behind being for vanilla items only and by default, mods are unable to provide their own `.cs` files. To fix this, ModUtils provides its own compiler to achieve the same functionality using the `ModUtils.compileUtils` class.

**Foreword**

The `ModUtils.compileUtils` class will compile mod `.cs` files immediately after all mod `.dll`s have been loaded. So the sequence of loading goes as follows:

1. `Eco` 
2. user configurable `.cs` files in `Mods/__core__/` and `Mods/UserCode/` 
3. all `.dll` mods in `Mods/` 
4. user configurable `.cs` files in `Mods/__modcore__/` and `Mods/ModUserCode/`*

This sequence of events means that `.cs` files outside of the vanilla folders have access to all items and properties defined in mods and vanilla Eco. However this also means that any vanilla `.cs` files do not have access to any definitions in `dll`s or non-vanilla `.cs` files.

Another limitation on how ModUtils has to handle `.cs` files is that it can only handle events once a copy of it has been loaded. Unfortunately this means that Eco will print a message to the console about each `.cs` file outside `Mods/__core__/` and `Mods/UserCode`.

**Setup**

Setup of `compileUtils` is very simple. It only proivdes 3 methods and 2 getters.

To signify that your mod uses mod provided `.cs` files, you will have to call: `ModUtils.compileUtils.registerDefaultModDirectories()`. Doing so will register the two directories `Mods/__modcore__/` and `Mods/ModUserCode` to be compiled. 

Your mod then only has to provide the files to be compiled inside `Mods/__modcore__/`. 

It is reccomended that your mod creates its own directory within the modcore directory, within which you can place your `.cs` files. This is purely for organizational reasons.

It is also reccomended that your mod creates the two directories `Mods/__modcore__/` and `Mods/ModUserCode` if they do not exist. This is so that any users of your mod can easily understand how mod provided `.cs` files work.

To create the default directories, the two readonly fields `ModUtils.compileUtils.defaultModsCorePath` and `ModUtils.compileUtils.defaultModsUserCodePath` are usefull to fetch the paths for the default directories.

**Custom root directories**

NOTE: IT IS RECCOMENDED TO ALWAYS USE THE DEFAULT ROOT DIRECTORIES FOR MODDED .CS FILES. DO NOT USE CUSTOM ONES UNLESS YOU HAVE A VALID REASON.

If you wish to use a different root directory, than the default `Mods/__modcore__/` and `Mods/ModUserCode`, `compileUtils` also provides a way to set your own paths.

Using `ModUtils.compileUtils.registerCoreDirectoryPath(string path)` and  `ModUtils.compileUtils.registerUserModDirectoryPaths(string path)`  you can set a root path for the core modded file directory and the user modded file directory respectively. 
