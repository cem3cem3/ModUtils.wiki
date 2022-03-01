To use ModUtils, there are some steps and some boilerplate code that needs to be included as part of your mod.

**Including ModUtils with your mod**

First of all, it is possible to just place the ModUtils.dll file in the Server/Mods/ folder and allow the EcoServer to load it along with any other mod. However, doing this does not guarantee that ModUtils will be loaded first and this can cause server loading problems.

Instead, it is preferred to include ModUtils as embedded data and load it on the first call to your mod. Doing this is as follows:

1. Place the compiled ModUtils.dll file somewhere in your project directory. This can also be a subdirectory, and for this example, its going to be in the path: `ExampleProject/ExampleProject/embedded/ModUtils.dll`

2. Edit your `.csproj` file and add the following `ItemGroup`:
```
<ItemGroup>
	<EmbeddedResource Include="embedded/ModUtils.dll" />
</ItemGroup>
```
A note here, you can replace `ModUtils.dll` with `*.dll` to include all dlls located in that directory. However, regular expression rules apply, so this example would not include sub directories.

3. Create or choose one of your classes to be the main class of your mod. This class will need to inherit `IServerPlugin`, which causes Eco to run its constructor after loading.

4. Add a static constructor to your main class with the following code:
```
// add assembly resolve for mod-utils only
AppDomain.CurrentDomain.AssemblyResolve += (sender, args) =>
{
	// get just the name of the requested assembly, ignoring the version
	string reqestedAssemblyName = args.Name.Substring(0, args.Name.IndexOf(","));

	// return null for requests other than ModUtils, to allow for subsequent calls to other assemblyresolves to handle the requested assembly
	if(reqestedAssemblyName != "ModUtils")
		return(null);
	
	// check if ModUtils is already loaded, and return it directly if so
	Assembly loadedAssembly = Array.Find(AppDomain.CurrentDomain.GetAssemblies(), (curElement) => curElement.GetName().Name == "ModUtils");
	if(loadedAssembly != null)
		return(loadedAssembly);

	// not loaded, load the ModUtils assembly from current embedded resource
	Stream stream = Assembly.GetExecutingAssembly().GetManifestResourceStream("ExampleProject.embedded.ModUtils.dll");

	// load data from the stream and build assembly
	Byte[] assemblyData = new Byte[stream.Length];
	stream.Read(assemblyData, 0, assemblyData.Length);
	Assembly tempAssembly = Assembly.Load(assemblyData);

	// return newly loaded assembly
	return(tempAssembly);
};
```
Make sure to change the line `.GetManifestResourceStream("ExampleProject.embedded.ModUtils.dll");` to pont to the path that you set, or else loading ModUtils.dll will fail. Also read the notes at the end of this page for additional detail regarding the static constructor.


**Version Incompatibilities**

Of course, implementing the loading of ModUtils as above will mean that the version of ModUtils that gets loaded will be the one that is contained within the first mod that Eco loads. If you want to ensure that only ModUtils above a certain version gets loaded, you would need to write your own implementation of the ModUtils assembly resolve event as well as make sure that your mod gets loaded first.

However, it is instead recommended to check the loaded ModUtils version and either print an error or a warning (depending on the severity of your requirements) and let the user know to update the mod using an outdated ModUtils, or to make changes in filenames and paths to make Eco load your mod first.


**Conclusion**

With this, when your mod is first loaded, it will then check its ebedded resources, and try to load ModUtils.dll. After this, the basic functionality of ModUtils can be used as part of your mod.

**Notes on the static constructor**

There are some pitfalls that need to be respected with the static constructor. 

Due to the way .Net handles its reference resolvements, only references that Eco has already loaded can be used here. Therefore it is advised to instead place any additional code into a separate method, and to call that method **after** the `AssemblyResolve` block.

This ensures that any calls to ModUtils.dll will occur once it has been registered to the AppDomain, and can therefore correctly resolve.