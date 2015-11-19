Provides an ```IScanner<T>``` that retrieves ```Assembly``` objects from an ```AppDomain``` using ```AppDomain.GetAssemblies()```. This scanner will automatically raise it's ```PropertyChanged``` and ```CollectionChanged``` events when it detects the ```AppDomain.AssemblyLoad``` event.

#### Definition
```cs
public interface IAppDomainScanner : IScanner<Assembly>
{
  AppDomain AppDomain { get; }
}

public static partial class ScannerFactory
{
  public static IAppDomainScanner CurrentDomain(
    this IScannerFactory factory);

  public static IAppDomainScanner AppDomain(
    this IScannerFactory factory,
    AppDomain appDomain);

  public static IAppDomainScanner AsScanner(
    this AppDomain appDomain,
    IScannerFactory factory);
}
```
