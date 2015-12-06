The `NCode.Scanners.Reflection` library provides additional scanners for `NCode.Scanners` that use `System.Reflection` to inspect assemblies and types which causes them to the loaded into the current `AppDomain`.

#### Scanners

The following scanner extension methods use the `System.Reflection` namespace to transform their input into the specified output.

Method           | Input        | Output       | Notes
-----------------|--------------|--------------| -----
GetAssemblyName  | FileInfo     | AssemblyName | Uses `FileInfo.FullName` without loading the assembly into the current AppDomain.
LoadAssembly     | AssemblyName | Assembly     | Causes the assembly to load into the current AppDomain.
GetDefinedTypes  | Assembly     | TypeInfo     |
GetExportedTypes | Assembly     | TypeInfo     |

#### Definition
```cs
public static partial class ScannerExtensions
{
  public static IScanner<AssemblyName> GetAssemblyName(
    this IScanner<FileInfo> source);

  public static IScanner<Assembly> LoadAssembly(
    this IScanner<AssemblyName> source);

  public static IScanner<TypeInfo> GetDefinedTypes(
    this IScanner<Assembly> source);

  public static IScanner<TypeInfo> GetExportedTypes(
    this IScanner<Assembly> source);
}
```