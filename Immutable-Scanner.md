Provides an ```IScanner<T>``` that returns a fixed collection of items. This scanner simply stores and returns the ```IEnumerable<T>``` sequence that was originally provided. Care must be taken with sequences that use deferred execution from ```LINQ``` such as ```SQL```.

#### Example
```cs
void Example()
{
  var factory = ScannerFactory.Create();

  var scannerFromEmpty = factory.Empty<Type>();
  var scannerFromParamsArray = factory.Immutable(typeof(short), typeof(int), typeof(long));
  var scannerFromExtensionMethod = Assembly.GetExecutingAssembly().GetTypes().AsScanner();
}
```

#### Definition
```cs
public static partial class ScannerFactory
{
  public static IScanner<T> Empty<T>(
    this IScannerFactory factory);

  public static IScanner<T> Immutable<T>(
    this IScannerFactory factory,
    params T[] source);

  public static IScanner<T> Immutable<T>(
    this IScannerFactory factory,
    IEnumerable<T> source);

  public static IScanner<T> AsScanner<T>(
    this IEnumerable<T> source,
    IScannerFactory factory);
}
```
