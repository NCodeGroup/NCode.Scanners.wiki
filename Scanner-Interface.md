```IScanner<T>``` provides a fluent interface that is used to scan (i.e. enumerate) for items of a certain type. An abstract <code>Scanner&lt;T&gt;</code> class is also available that provides some default implementation of the event handlers and the <code>ISupportFactory</code> interface.

#### Definition
```cs
public interface IScanner<out T> : ISupportFactory, INotifyPropertyChanged, INotifyCollectionChanged, IFluentInterface
{
  IEnumerable<T> Scan(IScanContext context);
}

public abstract class Scanner<T> : IScanner<T>
{
  // ...
}
```
