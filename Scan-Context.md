# Scan Context

A scan context provides the ability to specify additional options to the <code>Scan</code> method which various <code>IScanner&lt;T&gt;</code> implementations can use to alter their behavior at runtime.

```cs
public interface IScanOption
{
  // nothing
}
public interface IScanContext : ISupportFactory
{
  KeyedByTypeCollection<IScanOption> Options { get; }
}
```

# Example with Context and Option
The following is a crued example of an <code>IScanOption</code> that stores a <code>TypeName</code> which is used by a custom scanner to load and return a <code>Type</code> by name.

```cs
public class ExampleOption : IScanOption
{
  string TypeName { get; set; }
}
public class ExampleScanner : Scanner<Type>
{
  public IEnumerable<T> Scan(IScanContext context)
  {
    var typeName = context.Options.Find<ExampleOption>().TypeName
    // ...
    return Type.GetType(typeName);
  }
}
public static class Program
{
  private static void Main()
  {
    var factory = ScannerFactory.Create();
    var context = factory.CreateContext();

    var option = new ExampleOption { TypeName = typeof(Program).AssemblyQualifiedName };
    context.Options.Add(option);

    var scanner = new ExampleScanner();
    var types = scanner.Scan(context);
    // ...
  }
}
```