```IScanner<T>``` provides a fluent interface that is used to scan (i.e. enumerate) for items of a certain type.

#### Events
Scanner implementations raise the ```PropertyChanged``` event when an individual property on the scanner changes and then the ```CollectionChanged``` event when the contents of the scanner has changed.

#### Hierarchy
Related scanners may be composed in a hierarchy of parent-child scanners. These hierarchy of scanners notify each other when their dependent scanners have changed by propagating their events. In order to propagate events from parent-child hierarchies, child scanners will automatically subscribe to the parent's ```PropertyChanged``` and ```CollectionChanged``` events and then raise the corresponding event again for the child scanner. When the ```PropertyChanged``` event is re-raised, the property name for ```PropertyChangedEventArgs``` will always be the literal string ```"Parent"```. When the ```CollectionChanged``` event is re-raised, the changed action for ```NotifyCollectionChangedEventArgs``` will always have the ```NotifyCollectionChangedAction.Reset``` value. This behavior allows scanners to notify the entire hierarchy when any changes occur.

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

public interface IUseParentScanner<out T>
{
  IScanner<T> Parent { get; }
}

// helper classes...

public abstract class Scanner<T> : IScanner<T>
{
  // ...
}

// the following is used when the parent and child scanners use a different type
public abstract class UseParentScanner<TIn, TOut> :
  Scanner<TOut>,
  IUseParentScanner<TIn>
{
  // ...
}

// the following is used when the parent and child scanners use the same type
public abstract class UseParentScanner<T> :
  UseParentScanner<T, T>
{
  // ...
}
```
