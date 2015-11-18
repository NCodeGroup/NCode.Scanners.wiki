Provides an ```IScanner<T>``` that returns distinct items from another scanner by using an ```IEqualityComparer<T>``` to compare the items.

```cs
public interface IDistinctScanner<T> : IScanner<T>, IUseParentScanner<T>
{
  IEqualityComparer<T> Comparer { get; }
}

public static partial class ScannerExtensions
{
  public static IDistinctScanner<T> Distinct<T>(this IScanner<T> source) { /* ... */ }
  public static IDistinctScanner<T> Distinct<T>(this IScanner<T> source, IEqualityComparer<T> comparer) { /* ... */ }
}
```
