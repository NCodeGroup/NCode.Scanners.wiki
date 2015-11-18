The ```IScannerFactory``` interface itself only contains 2 members. Its purpose is to allow others to provide their own implementations of scanners by using extension methods on the ```IScannerFactory``` interface with additional factory methods.

#### Definition
```cs
public interface IScannerFactory : ISupportFactory
{
  event ContextCreatedHandler ContextCreated;
  IScanContext CreateContext();
}

public interface ISupportFactory
{
  IScannerFactory Factory { get; }
}

public static partial class ScannerFactory
{
  public static IScannerFactory Create() { /* ... */ }
  public static IScanner<T> Empty<T>(this IScannerFactory factory) { /* ... */ }
  // ...
}
```