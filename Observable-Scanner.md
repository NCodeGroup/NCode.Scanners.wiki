Provides an ```IScanner<T>``` that returns items from an observable collection and monitors for changes with ```INotifyCollectionChanged```.

#### Events
When items are added to the observable collection, this scanner will also raise it's ```PropertyChanged``` and ```CollectionChanged``` events.

#### Definition
```cs
public interface IObservableScanner<out T, out TCollection> : IScanner<T>
  where TCollection : IReadOnlyCollection<T>, INotifyCollectionChanged
{
  TCollection Items { get; }
}

public static partial class ScannerFactory
{
  public static IObservableScanner<T, ObservableCollection<T>> Observable<T>(
    this IScannerFactory factory,
    ObservableCollection<T> collection);

  public static IObservableScanner<T, ReadOnlyObservableCollection<T>> Observable<T>(
    this IScannerFactory factory,
    ReadOnlyObservableCollection<T> collection);
}
```
