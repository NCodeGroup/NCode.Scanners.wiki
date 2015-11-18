Provides an ```IScanner<T>``` that combines a collection of ```IScanner<T>``` objects. This scanner will propagate any events from it's collection of scanners.

#### Definition
```cs
public interface IAggregateScanner<T> : IScanner<T>
{
  ICollection<IScanner<T>> Scanners { get; }
}

public static partial class ScannerFactory
{
  public static IAggregateScanner<T> Aggregate<T>(this IScannerFactory factory, params IScanner<T>[] source) { /* ... */ }
  public static IAggregateScanner<T> Aggregate<T>(this IScannerFactory factory, IEnumerable<IScanner<T>> source) { /* ... */ }
}

public static partial class ScannerExtensions
{
  public static IAggregateScanner<T> Aggregate<T>(this IScanner<T> source, params IScanner<T>[] scanners) { /* ... */ }
  public static IAggregateScanner<T> Aggregate<T>(this IScanner<T> source, IEnumerable<IScanner<T>> scanners) { /* ... */ }
}
```
