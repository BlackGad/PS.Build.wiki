## Description
Explorer service helps to get information about build environment.

## Definition
Type definition [page](https://github.com/BlackGad/PS.Build/blob/master/PS.Build/Services/IExplorer.cs).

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