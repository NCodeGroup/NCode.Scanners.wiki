Provides an ```IScanner<T>``` that can filter items from it's parent scanner by using function delegates to include and exclude items. Note that the methods on this scanner always append additional include or exclude function predicates.

#### Include
Fluent method that adds additional function predicates to _include_ items from the parent scanner.

#### Exclude
Fluent method that adds additional function predicates to _exclude_ items from the parent scanner.

#### Definition
```cs
public interface IFilterScanner<out T> : IScanner<T>, IUseParentScanner<T>
{
  IFilterScanner<T> Include(Func<IScanContext, T, bool> predicate);
  IFilterScanner<T> Exclude(Func<IScanContext, T, bool> predicate);
}

public static partial class ScannerExtensions
{
  public static IFilterScanner<T> Include<T>(this IScanner<T> source, Func<T, bool> predicate);
  public static IFilterScanner<T> Include<T>(this IScanner<T> source, Func<IScanContext, T, bool> predicate);

  public static IFilterScanner<T> Exclude<T>(this IScanner<T> source, Func<T, bool> predicate);
  public static IFilterScanner<T> Exclude<T>(this IScanner<T> source, Func<IScanContext, T, bool> predicate);
}
```
