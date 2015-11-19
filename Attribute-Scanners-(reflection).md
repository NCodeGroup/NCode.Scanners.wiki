```cs
public static partial class ScannerExtensions
{
  public static IFilterScanner<T> IsDefined<T>(
    this IScanner<T> source,
    Type attributeType,
    bool inherit);

  public static IFilterScanner<T> IsDefined<T, TAttribute>(
    this IScanner<T> source,
    Func<IScanContext, T, TAttribute, bool> predicate,
    bool inherit);

  public static IFilterScanner<T> IsDefined<T, TAttribute>(
    this IScanner<T> source,
    Func<T, TAttribute, bool> predicate,
    bool inherit);

  public static IFilterScanner<T> IsDefined<T, TAttribute>(
    this IScanner<T> source,
    Func<TAttribute, bool> predicate,
    bool inherit);
}
```
