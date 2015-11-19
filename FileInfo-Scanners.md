Multiple scanners are provided as ```IScanner<System.IO.FileInfo>``` that return a listing of files from various locations. The ```FileInfo``` class was chosen as the scanner type so that the results may be filtered using any of the file attributes (i.e. name, modified datetime, etc).

#### Errors
All of these scanners will ignore the following errors and continue scanning
* ```UnauthorizedAccessException```
* ```DirectoryNotFoundException```
* ```SecurityException```
* ```IOException```
* Any additional ```Exception``` that is registered in the ```ITransformIgnoreException``` scan option with the ```"EnumerateFiles"``` literal.

#### FilesInLocalPath
These scanners will search for ```.DLL``` and ```.EXE``` files in the current application directory using the same probing logic as the .NET runtime.

The following directories are used in the search
* ```AppDomain.BaseDirectory```
* ```AppDomain.RelativeSearchPath``` (split into an array using the ```;``` delimiter)

```cs
public static partial class ScannerFactory
{
  // defaults to .DLL and .EXE
  public static IScanner<FileInfo> FilesInLocalPath(
    this IScannerFactory factory);

  public static IScanner<FileInfo> FilesInLocalPath(
    this IScannerFactory factory,
    IEnumerable<string> patterns,
    SearchOption option = SearchOption.TopDirectoryOnly);
}
```

#### FilesInDirectory
These scanners search the specified directories for their file contents using various patterns and options.

```cs
public static partial class ScannerFactory
{
  // defaults to .DLL and .EXE
  public static IScanner<FileInfo> FilesInDirectory(
    this IScannerFactory factory,
    string directory,
    SearchOption option = SearchOption.TopDirectoryOnly);

  public static IScanner<FileInfo> FilesInDirectory(
    this IScannerFactory factory,
    string directory,
    IEnumerable<string> patterns,
    SearchOption option = SearchOption.TopDirectoryOnly);

  // defaults to .DLL and .EXE
  public static IScanner<FileInfo> FilesInDirectory(
    this IScannerFactory factory,
    IEnumerable<string> directories,
    SearchOption option = SearchOption.TopDirectoryOnly);

  public static IScanner<FileInfo> FilesInDirectory(
    this IScannerFactory factory,
    IEnumerable<string> directories,
    IEnumerable<string> patterns,
    SearchOption option = SearchOption.TopDirectoryOnly);
}
```
