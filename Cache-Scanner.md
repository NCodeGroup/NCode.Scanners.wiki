Provides an ```IScanner<T>``` that automatically caches items from another scanner. In addition to propagating the events from it's parent, this scanner will also cache the items from it's parent and continue to return those items until the cache is invalidated. The cache of items will be invalidated automatically when the parent raises it's ```CollectionChanged``` event or when the ```Invalidate``` method is called.

#### Definition
```cs
public interface ICacheScanner<out T> : IScanner<T>, IUseParentScanner<T>
{
  void Invalidate();
}

public static partial class ScannerExtensions
{
  public static ICacheScanner<T> Cache<T>(this IScanner<T> source) { /* ... */ }
}
```
