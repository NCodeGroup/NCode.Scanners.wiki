Provides an ```IScanner<T>``` that can _project_ items into another representation using a function delegate. Both _one-to-one_ and _one-to-many_ projections are supported.

#### Purpose
Here are a couple of examples where projections are useful
* one-to-one
  * from an ```AssemblyName``` to an ```Assembly``` (i.e. load via reflection)
* one-to-many
  * from a ```Directory``` to it's list of ```Files``` (i.e. search the file system)
  * from an ```Assembly``` to it's list of ```Types```
  * from an ```AppDomain``` to it's list of loaded ```Assemblies```

#### Definition
```cs
public interface ITransformScanner<out TIn, out TOut> :
  IScanner<TOut>,
  IUseParentScanner<TIn>
{
  // nothing
}

public static partial class ScannerExtensions
{
  public static ITransformScanner<TIn, TOut> Transform<TIn, TOut>(
    this IScanner<TIn> source,
    Func<TIn, TOut> transform);

  public static ITransformScanner<TIn, TOut> Transform<TIn, TOut>(
    this IScanner<TIn> source,
    Func<IScanContext, TIn, TOut> transform);

  public static ITransformScanner<TIn, TOut> Transform<TIn, TOut>(
    this IScanner<TIn> source,
    Func<TIn, IEnumerable<TOut>> transform);

  public static ITransformScanner<TIn, TOut> Transform<TIn, TOut>(
    this IScanner<TIn> source,
    Func<IScanContext, TIn, IEnumerable<TOut>> transform);
}
```
