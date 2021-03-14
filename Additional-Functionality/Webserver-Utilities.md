ModUtils also allows for additions to Ecos web interface. However, using this functionality requires the use of a 3rd party library called [Harmony](https://github.com/pardeike/Harmony). This is not included as part of ModUitls, and as such it and its dependencies must be embedded as part of your mod. See `Loading additional libraries` on how to do this.

**Serving static files**

Static files are any resources that will be served to the user without any runtime modifications. These can be embedded as with libraries, or be provided as separate files, provided with your mod.

Only embedded files will be shown in the example below, as this is more complicated and other types of files can be provided with a different `FileProvider`.

As with external libraries, static files are embedded in much of the same way, with a `<EmbeddedResource>` tag. To then serve these files, the code below may be used: 

```
StaticFileOptions embededStaticFileOptions = new StaticFileOptions
{
	FileProvider = new EmbeddedFileProvider(typeof(ExampleProjectMain).Assembly, "ExampleProjectMain.embedded.static"),
	RequestPath = ""
};

webUtils.RegisterStaticFileForWebserver(embededStaticFileOptions, 100);
```

This code will create a new `StaticFileOptions` object which includes two main parts:
The `FileProvider` and the `RequestPath`.


The `FileProvider` has to be FileProvider object and is the mechanism with which files are read into the webserver. 

In this example an `EmbeddedFileProvider` is passed in, that is referencing the current assembly (Assuming ExampleProjectMain is a class in the current assembly). 

As its second argument it then points to a single file or directory, from which embedded files are loaded. The EmbeddedFileProvider will respect the path for these files and as such an example file under the path `ExampleProjectMain.embedded.static.somedir.index.html` will be reachable from the webserver as `RequestPath/somedir/index.html`. More on what `RequestPath` is below.

The `RequestPath` is the base path on the webserver that the given static files will be reachable under. A request path of `""` would be the `"http://domain/"` path on the webserver and `"somepath"` would be reachable under `"http://domain/somepath/"`. Note that files under the same path may be overridden with others if multiple FileProviders serve under the this path.


Once the StaticFileOptions object is created, this is then passed into `ModUtils.webUtils.RegisterStaticFileForWebserver(StaticFileOptions, priority);` which will then include the options as part of the webserver.

The priority argument here specifies in what positions the given options should be included in. The priority of `>= 0` will add the given options before Ecos own files and a priority `< 0` will do so after. This is only relevant when your mod should replace a file provided by Eco or another mod.


**Serving Dynamic Content**

The Eco webserver utilizes what is called an [MVC paradigm](https://docs.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-5.0). Normally Mods will not get registered to the discovery path for the webserver, but ModUtils provides a way of doing so.

To register your assembly for MVC discoverability, run the command `ModUtils.webUtils.MarkAssemblyForMvc(assembly)` where `assembly` is your mods assembly. Now the ecoserver will discover and server any MVC sites added by your mod.