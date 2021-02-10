One of the most useful extensions is the Log method. This functions as the alternative to ``Debug.LogFormat()``.
Normally the module's name, as well as the formatting would have to be repeatedly added. However, this is done for you.
Use the keyword "this" to access the function, since it needs an instance of ``ModuleScript``.
```cs
this.Log("Hello World!"); // Debug.LogFormat("[{0} #{1}]: Hello World!", KMBombModule.ModuleDisplayName, moduleId);
```

You can also specify the type of logging.
```cs
this.Log("Hello World!", LogType.Warning); // Debug.LogWarningFormat("[{0} #{1}]: Hello World!", KMBombModule.ModuleDisplayName, moduleId);
```

Use ``Format()`` to add variables within the log.
```cs
string arg = "World";
this.Log("Hello {0}!".Format(arg)); // Debug.LogFormat("[{0} #{1}]: Hello {2}!", KMBombModule.ModuleDisplayName, moduleId, arg);
```