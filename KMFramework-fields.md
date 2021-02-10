Public fields from the KMFramework can be imported into ``ModuleScript`` to do things for you by overriding a property.
The names of the properties are the same as the datatype.

Example:
```cs
public class MyModuleScript : ModuleScript
{
    public KMBombModule Module;
    internal override KMBombModule KMBombModule { get { return Module; } }
}
```

In the case of ``KMBombModule``, there is 1 event. To assign the event, another override is performed:
```cs
internal override KMBombModule.KMModuleActivateEvent OnActivate { get { return Activate(); } }

private KMBombModule.KMModuleActivateEvent Activate()
{
    return () =>
    {
        // Insert your code here. Anything outside this lambda will not run.
    };
}
```

Alternatively, you can assign the function directly in the property.
```cs
internal override KMBombModule.KMModuleActivateEvent OnActivate 
{ 
    get 
    {
        return () =>
        {
            // Insert your code here. Anything outside this lambda will not run.
        };
    } 
}
```

KMSelectables work a bit differently. They are a 2-dimensional array. This is to support both singular and multiple KMSelectables within a single variable.
Here is an example of both being used. Notice how the singular KMSelectables mean that a separate array has to be created.
```cs
public KMSelectable Component;
public KMSelectable[] Buttons;
internal override KMSelectable[][] KMSelectable { get { return new[] { Buttons, new KMSelectable[] { Component } }; } }
```

To assign them events, you do the same as before, however the method needs to have an integer argument. This is where the index gets passed in, since it's deemed most flexible. Importing the KMSelectable instead is easy, since you can index with for example ``KMSelectable[0][i]``.
```cs
internal override Func<int, KMSelectable.OnInteractHandler>[] OnInteract 
{ 
    get 
    { 
        return new Func<int, KMSelectable.OnInteractHandler>[] 
        { 
            HandlePresses, 
            (i) => () => _isSelected = true 
        }; 
    } 
}
```