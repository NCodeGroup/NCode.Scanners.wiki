Provides an ```IScanner<T>``` that can filter items from it's parent scanner by using function delegates to _include_ or _exclude_ items. Note that the methods on this scanner always append additional include or exclude function predicates. This means that multiple include or exclude predicates use ```OR``` logic. Also both methods return the fluent ```IFilterScanner<T>``` interface so that additional predicates may be added.

#### Events
This scanner will raise the corresponding changed events whenever additional function delegates are added.

#### Predicate
Two variations for the function predicates are supported. The first variation only accepts the item and returns a boolean. The second variation also accepts the ```IScanContext``` to use any options at runtime. With both variations, the function predicate should use deterministic logic since detecting changes in the delegate itself is not feasible.

#### Definition
```cs
public interface IFilterScanner<out T> : IScanner<T>, IUseParentScanner<T>
{
  IFilterScanner<T> Include(Func<IScanContext, T, bool> predicate);
  IFilterScanner<T> Exclude(Func<IScanContext, T, bool> predicate);
}

public static partial class ScannerExtensions
{
  public static IFilterScanner<T> Include<T>(
    this IScanner<T> source,
    Func<T, bool> predicate);

  public static IFilterScanner<T> Include<T>(
    this IScanner<T> source,
    Func<IScanContext, T, bool> predicate);

  public static IFilterScanner<T> Exclude<T>(
    this IScanner<T> source,
    Func<T, bool> predicate);

  public static IFilterScanner<T> Exclude<T>(
    this IScanner<T> source,
    Func<IScanContext, T, bool> predicate);
}
```
