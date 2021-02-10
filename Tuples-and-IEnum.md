## Tuple

This tuple datatype works exactly as any other implementation of tuples. It supports 1-9 elements. Unfortunately each type has to be explicitly specified.
```cs
var tuple = new Tuple<int, string>(-1, "foo");
Debug.Log(tuple.Item1 + tuple.Item2); // "-1foo"
```

Note that because it's a struct and not a class, a variable which is a tuple is not referenced. This makes it easy to copy tuples.
```cs
var otherTuple = tuple; // tuple copies all of it's values to otherTuple.
```

It also has a ToArray property, which can be useful in situations where you need to grab all of them.
```cs
Debug.Log(tuple.ToArray.Join(", ")); // "-1, foo"
```

## IEnum (BetterIEnumerators)

If you want to know if an enumerator is running, there is a class dedicated to this. Create an instance like this. (This example assumes that the script is deriving from ``MonoBehaviour`` or ``ModuleScript``
```cs
var ienum = new IEnum(ExampleMethod, this);

IEnumerator ExampleMethod()
{
}
```

Then you can initiate it by using RunCoroutine, and check if it's running. In this example the coroutine is started, and the script waits until it has finished.
```cs
ienum.RunCoroutine();
yield return new WaitWhile(() => ienum.IsRunning);
```

You can still have arguments for the coroutines, up to 4 of them. Func<> does not support more than 5 in C# 4.