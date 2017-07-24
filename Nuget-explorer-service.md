## Description
Add ability to explore installed packages in solution.

### Members
![][holder] ![][holder] | Name          |Description
------------------------|---------------|-----------
![][method]             | `FindPackage` | Returns Nuget package information for package that was already installed (Any project in solution). 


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