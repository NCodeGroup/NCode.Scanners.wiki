These scanners provides filters for ```TypeInfo``` using the ```IsAssignableFrom``` function from reflection.

```cs
public static partial class ScannerExtensions
{
  public static IFilterScanner<TypeInfo> IsAssignableFrom(
    this IScanner<TypeInfo> source,
    Type type);

  public static IFilterScanner<TypeInfo> IsAssignableFrom<T>(
    this IScanner<TypeInfo> source);
}
```
