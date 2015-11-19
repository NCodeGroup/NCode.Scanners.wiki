These scanners provides filters for any items that support attributes with ```ICustomAttributeProvider``` such as
* ```Assembly```
* ```Type```
* ```TypeInfo```

#### Predicate
Multiple variations for the attribute predicate are supported including inspecting the attribute instance itself.

#### Definition
```cs
public static partial class ScannerExtensions
{
  // all of these functions specify the following generic type constraints:
  // where T : ICustomAttributeProvider
  // where TAttribute : Attribute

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
