TP Support should be handled in a separate script file, this time deriving from ``TPScript``. You can give a reference to the module, and attach it to the prefab. Unlike ``ModuleScript``, ``TPScript`` forces you to override all of its properties, since TP functionality does not vary.

```cs
using EmikBaseModules;

public class MyModuleTPScript : TPScript
{
    public MyModuleScript MyModule;

    internal override string TwitchHelpMessage { get { return @"!{0} examplecommand"; } }

    internal override IEnumerator ProcessTwitchCommand(string command)
    {
    }

    internal override IEnumerator TwitchHandleForcedSolve()
    {
    }
}
```