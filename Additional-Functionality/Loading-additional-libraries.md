A key feature of ModUtils is to allow for mods to load additional libraries as well as to make sure that these assemblies do not get double loaded. These can include system libraries as well as any other third party libraries. This is facilitated by the `ModUtils.assemblyResolve` class.

**Embedding Other Libraries**

Much the same as embedding ModUtils.dll, other libraries also get loaded with an `<EmbeddedResource>` tag. See `Using ModUtils` for more information.

Note: .net does not handle an embedded directory structure as you may expect. Depending on the function used to fetch paths to embedded files, the result will be a dot separated file path and extracting just the filename of your embedded resource may be non-trivial.

**Registering Embedded Libraries With ModUtils**

Registering an embedded library is done with the function `ModUtils.assemblyResolve.RegisterEmbeddedAssembly(Assembly, ResourcePath)`. 

The Assembly argument is the assembly in which the embedded library resides. Usually, this will be the current assembly, and can thus be given the output of `typeof(ExampleProjectMain).Assembly` where `ExampleProjectMain` needs to be changed to any class that is part of your mod.

The ResourcePath argument is the dot separated path to the embedded library to load. For instance, as with the example on the page Using ModUtils, a resource in `ExampleProject/ExampleProject/embedded/SomeLibrary.dll` would become the path `ExampleProject.embedded.SomeLibrary.dll`. Note the lack of distinction between file extensions and directories.

**Automatic registering of Embedded Libraries**

While it is possible to manually enter a new call to `ModUtils.assemblyResolve.RegisterEmbeddedAssembly(Assembly, ResourcePath)` for each library, there is also a more automated way of doing so.

The function `Assembly.GetManifestResourceNames()` will fetch all embedded resource file paths that are included in the given assembly. However, this includes any resource, so it is necessary to check if the given resource should be loaded or not by its extension.

Here is an example of a loop to load all embedded libraries in the current assembly:

```
Assembly thisAssembly = typeof(ItemSystemCore).Assembly;
foreach(string curResourceString in thisAssembly.GetManifestResourceNames())
{
	// skip non-dll resources
	if(!curResourceString.EndsWith(".dll"))
		continue;
	assemblyResolve.RegisterEmbeddedAssembly(thisAssembly, curResourceString);
}
```

**What happens when multiple mods embed the same Library**

When multiple mods, using modUtils, have the same embedded library, modUtils will try to load the highest version of that library that has been registered.

An exception to this is when the given library has been registered and then subsequently been used before another mod has registered their own copy. In this case, when registering the given library, modUtils will check if the newly registered assembly has a higher version, and if so, print a warning message in the server console.

In no case will a loaded libraries be replaced once loaded. This includes older versions of that library. If as a user or moder, you wish to make sure to load the newer library instead, you will have to get your mod to load first. This can be done by placing your mods dll into different places under the `Mods/` folder. Unfortunately, the order in which mods will be loaded is not guaranteed to be in an easy-to-understand form. Try placing your dll into different folders and subfolders as well as renaming it  until Eco loads everything in the order you want.

If you need to override an embedded library (for instance, to force a specific version to load), you can place the library dll directly into somewhere under the `Mods/`  folder. The same load order applies as outlined above however the library will be loaded by Eco immediately as long as it gets loaded before any other mods and wont get overridden by any embedded versions.

**Debugging library resolving** 

If you have issues with resolving embedded libraries, or have to debug conflicts with other mods, modUtils provides a way to turn on debug messages.

To turn on these messages, set `assemblyResolve.LogAssemblyResolveEvents` to `true`. After it has been set to true (note that messages will only be printed AFTER this has been set. Your mod (or a dummy mod that only sets this variable) may have to be loaded before another to see events prior to this.) assembly load events handled by modUtils will be printed.

**Notes on Loading Libraries**

Please note that while most .net libraries are cross-platform compatible, this is not the case for all. This includes system libraries and as such all platforms that your mod should support, needs to have its own version of the library loaded.

As such the automated library loading code above is incomplete and would have to check if the correct version of the mod is getting registered.

Finding the current platform can easily be done with the command: `RuntimeInformation.IsOSPlatform(OSPlatform.Linux)` which will return `true` if the current platform is, in this case, Linux.

Getting platform specific libraries for each platform is a bit more tricky. For System libraries, these are included as part of an installation of .net. However, only the current platforms libraries are included in this, and such an install on another platform may be necessary to get that platforms versions of the libraries.