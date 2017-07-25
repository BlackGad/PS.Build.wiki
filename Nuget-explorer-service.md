## Description
Add ability to explore installed packages in solution.

### INugetExplorer reference
Nuget explorer service povider.
<table>
  <colwidth="50">
  <tr>
    <th></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>FindPackage</td>
    <td>Returns Nuget package information for package that was already installed (Any project in solution).
      <dl>
        <dt>packageId : string</dt>
        <dd>Nuget package ID</dd>
        <dt>Returns : INugetPackage</dt>
        <dd>Installed package information or null if package was not found.</dd>
      </dl>
    </td>
  </tr>
</table>

### INugetPackage reference
Represents generic Nuget package information.
<table>
  <colwidth="50">
  <tr>
    <th></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Folder</td>
   <td>Gets stored folder.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>ID</td>
   <td>Gets Nuget package ID.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Version</td>
   <td>Gets Nuget package version.</td>
  </tr>
</table>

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