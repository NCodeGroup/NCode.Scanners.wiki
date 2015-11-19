Provides an ```IScanner<T>``` that uses ```ReflectionContext``` to customize the representation of an object using a reflection context. See the MSDN documentation about [CustomReflectionContext] for more details.

#### Definition
```cs
public interface IReflectionScanner<out T> : IScanner<T>, IUseParentScanner<T>
{
  ReflectionContext ReflectionContext { get; }
}

public static partial class ScannerExtensions
{
  public static IReflectionScanner<Assembly> Reflect(
    this IScanner<Assembly> source,
    ReflectionContext context);

  public static IReflectionScanner<TypeInfo> Reflect(
    this IScanner<TypeInfo> source,
    ReflectionContext context);
}
```

[CustomReflectionContext]: https://msdn.microsoft.com/en-us/library/system.reflection.context.customreflectioncontext(v=vs.110).aspx
