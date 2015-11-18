```IScanner<T>``` provides a fluent interface that is used to scan (i.e. enumerate) for items of a certain type. An abstract ```Scanner<T>``` class is also available that provides some default implementation of the event handlers and the ```ISupportFactory``` interface.

#### Events
Scanner implementations raise the ```INotifyPropertyChanged``` event when an individual property on the scanner changes and then the ```INotifyCollectionChanged``` event when the contents of the scanner has changed. This allows for hierarchical scanners (i.e. scanners with parent-child relationships) to be notified when their dependent scanners have changed. Also, scanners that depend on other scanners propagate any events so that the entire hierarchy is notified of changes as well.

#### Definition
```cs
public interface IScanner<out T> :
  ISupportFactory,
  INotifyPropertyChanged,
  INotifyCollectionChanged,
  IFluentInterface
{
  IEnumerable<T> Scan(IScanContext context);
}

public abstract class Scanner<T> : IScanner<T>
{
  // ...
}
```