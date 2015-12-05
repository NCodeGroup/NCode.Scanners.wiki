The `NCode.Scanners.Reflection` library provides additional scanners for `NCode.Scanners` that use `Reflection` to inspect assemblies and types which causes them to the loaded into the current `AppDomain`.

Scanner Method   | Input                            | Output                           | Notes
-----------------|----------------------------------|----------------------------------| -----
GetAssemblyName  | `System.IO.FileInfo`             | `System.Reflection.AssemblyName` | Uses `FileInfo.FullName` without loading the assembly into the current AppDomain.
LoadAssembly     | `System.Reflection.AssemblyName` | `System.Reflection.Assembly`     | Causes the assembly to load into the current AppDomain.
GetDefinedTypes  | `System.Reflection.Assembly`     | `System.Reflection.TypeInfo`     |
GetExportedTypes | `System.Reflection.Assembly`     | `System.Reflection.TypeInfo`     |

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