## Log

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

## Button

Button is a multi-purpose method that covers general behaviour for pushing a button.
```cs
Selectable.Button( // Requires instance of a KMSelectable.
    audio: Audio // Instance of KMAudio.
    transform: Transform, // The location of the sound. (if a sound is played)
    intensityModifier: 1, // The amount of bomb movement and controller vibration.
    customSound: "Foo", // The custom sound effect's name.
    gameSound: KMSoundOverride.SoundEffect.ButtonPress // The in-game sound effect.
    ignoredCondition: IsSolve); // The condition to not run any of the code, in this example the button will not give feedback if the module's solved.
```

## Play

Play is a faster way to cover both ``KMAudio``'s ``PlaySoundAtTransform`` and ``PlayGameSoundAtTransform``.
Example:
```cs
Audio.Play(transform: transform, customSound: "Foo", gameSound: KMSoundOverride.SoundEffect.ButtonPress);
```

## Color methods
These ones are pretty self-explanatory, so here they are.
- Replace() => Returns the color where the arguments specified replace the RGBA components.
- Add() => Returns the color where the arguments specified add to the RGBA components.
- IsAnyEqual() => If any color in an array matches the target color.
- IsEqual() => Returns true if both colors are the same.
- SetIntertwinedColor() => Returns a mix of the two colors.
- IsIndexNull() => Returns true if array is null, index is out of range of array specified, or element of array specified is null.

## Other general methods
These ones are pretty self-explanatory, so here they are.
- Append<T>() => Appends an item to an Enumerable or array.
- Ranges() => Returns an array of random int/float.
- RandomBools() => Returns an array of random booleans.
- ForEach<T>() => Inline foreach loop.
- EnumAsArray<T>() => Returns an array of all elements in an enum.
- ToLower<T>() => Returns the character as lowercase.
- Format() => Returns the formatted string.