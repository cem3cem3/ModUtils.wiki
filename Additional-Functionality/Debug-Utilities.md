To allow for simpler ways to debug your mod while you develop, ModUtils comes with the `ModUtils.debug` class.

This class contains functions to print various debugging information.

**Setup**

The debug class will not always print debugging information, unless it is specifically told to do so for your assembly. This is to allow for modders to include debug logging data in their mod, that will only get printed when the mod is set to do so.

To enable debugging prints to be logged from the current assembly, run the command:
`ModUtils.debug.EnableDebugPrints(typeof(ExampleProjectMain).Assembly);` where `ExampleProjectMain` is a class in your mod. For convenience, you may place this command in a preprocessor directive, to only call it when in debug mode.

This will allow calls to `ModUtils.debug.PrintDebugLine(message)` and `ModUtils.debug.PrintDebug(message)` to print messages to the log. If color is enabled on your console, these will show up as yellow, and will have the [Warn] tag in the logs to make it easy to differentiate debug lines.