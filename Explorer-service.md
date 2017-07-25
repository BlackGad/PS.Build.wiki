## Description
Explorer service helps to get information about build environment.

### IExplorer reference
Explorer service interface
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Directories</td>
   <td>Gets the path to the special folder that is identified by the specified enumeration.<br/>
        <b><i>Type : IReadOnlyDictionary&lt;BuildDirectory, string&gt;</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Items</td>
   <td>Gets MSBuild item list grouped by the specified enumeration.<br/>
        <b><i>Type : IReadOnlyDictionary&lt;BuildItem, IReadOnlyList&lt;IItem&gt;&gt;</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Properties</td>
   <td>Gets MSBuild specific properties that is identified by the specified enumeration.<br/>
        <b><i>Type : IReadOnlyDictionary&lt;BuildProperty, string&gt;</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>References</td>
   <td>Gets MSBuild Refererence item list.<br/>
        <b><i>Type : IReadOnlyList&lt;IItem&gt;</i></b>
   </td>
  </tr>
</table>


## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.IExplorer)
```
## Example
Copy all compiled items after build to target folder with same file structure
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members

    private void PostBuild(IServiceProvider provider)
    {
        var explorer = (IExplorer)provider.GetService(typeof(IExplorer));
        foreach (var compileItem in explorer.Items[BuildItem.Compile])
        {
            try
            {
                var copyDirectory = Path.Combine(explorer.Directories[BuildDirectory.Target],
                                                 compileItem.RelativeDir);
                if (!Directory.Exists(copyDirectory)) Directory.CreateDirectory(copyDirectory);

                var copyPath = Path.Combine(copyDirectory, compileItem.Filename + compileItem.Extension);
                File.Copy(compileItem.FullPath, copyPath, true);
            }
            catch
            {
                //Nothing
            }
        }
    }

    #endregion
}
```