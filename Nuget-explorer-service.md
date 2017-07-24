## Description
Add ability to explore installed packages in solution.

### Members
<dl>
<table>
  <col width="16">
  <tr>
    <th></th>
    <th>Name</th> 
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>FindPackage(string)</td> 
    <td>Returns Nuget package information for package that was already installed (Any project in solution)</td>
  </tr>
</table>
</dl>

## Definition
Type definition [page](https://github.com/BlackGad/PS.Build/blob/master/PS.Build/Services/INugetExplorer.cs).

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.INugetExplorer)
```

## Example
Prints information about "Automapper" nuget package
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members

    private void PostBuild(IServiceProvider provider)
    {
        var nugetExplorer = (INugetExplorer)provider.GetService(typeof(INugetExplorer));
        var automapperPackage = nugetExplorer.FindPackage("Automapper");
        if (automapperPackage != null && Debugger.IsAttached)
        {
            Debug.WriteLine(automapperPackage.Folder);
            Debug.WriteLine(automapperPackage.ID);
            Debug.WriteLine(automapperPackage.Version);
        }
    }

    #endregion
}
```
[method]: https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg
[holder]: https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/Placeholder.png