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

### IItem reference
Wrapped MSBuild item.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>AccessedTime</td>
   <td>Contains the timestamp from the last time the item was accessed.<br/>
        <b><i>Type : DateTime</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>CreatedTime</td>
   <td>Contains the timestamp from when the item was created.<br/>
        <b><i>Type : DateTime</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Directory</td>
   <td>Contains the directory of the item, without the root directory.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Extension</td>
   <td>Contains the file name extension of the item.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Filename</td>
   <td>Contains the file name of the item, without the extension.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>FullPath</td>
   <td>Contains the full path of the item.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Identity</td>
   <td>The item specified in the Include attribute.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Metadata</td>
   <td>Metadata assigned to every item upon creation.<br/>
        <b><i>Type : IReadOnlyDictionary&lt;string, string&gt;</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>ModifiedTime</td>
   <td>Contains the timestamp from the last time the item was modified.<br/>
        <b><i>Type : DateTime</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>RecursiveDir</td>
   <td>If the Include attribute contains the wildcard **, this metadata specifies the part of the path that replaces the
wildcard. For more information on wildcards,
How to: Select the Files to Build.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>RelativeDir</td>
   <td>Contains the path specified in the Include attribute, up to the final backslash (\).<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>RootDir</td>
   <td>Contains the root directory of the item.<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
</table>

### BuildDirectory reference
Specifies enumerated constants used to retrieve directory paths to MSBuild special folders.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Solution</td>
   <td>The directory of the solution (defined as drive + path); includes the trailing backslash '\'.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Project</td>
   <td>The directory of the project (defined as drive + path); includes the trailing backslash '\'.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Target</td>
   <td>The directory of the primary output file for the build (defined as drive + path); includes the trailing backslash
'\'.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Intermediate</td>
   <td>Path to the directory specified for intermediate files.</td>
  </tr>
</table>

### BuildItem reference
Specifies enumerated constants used to retrieve common MSBuild project items.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Internal</td>
   <td>Represents internal files that should have no role in the build process and will not be included to any MSBuild
item list.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>None</td>
   <td>Represents files that should have no role in the build process.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Compile</td>
   <td>Represents the source files for the compiler.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>EmbeddedResource</td>
   <td>Represents resources to be embedded in the generated assembly.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Resource</td>
   <td>Embeds the file in a shared (by all files in the assembly with similar setting) assembly manifest resource named
AppName.g.resources.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Content</td>
   <td>Represents files that are not compiled into the project, but may be embedded or published together with it.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>AdditionalFiles</td>
   <td>Represents additional files.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Page</td>
   <td>Used to compile a xaml file into baml. The baml is then embedded with the same technique as Resource (i.e.
available as `AppName.g.resources)</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>EntityDeploy</td>
   <td>Represents files that will be deploed with EntityDeploy task</td>
  </tr>
</table>

### BuildProperty reference
Specifies enumerated constants used to retrieve common MSBuild properties.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>ProjectFile</td>
   <td>Represents project filename.</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Configuration</td>
   <td>The configuration that you are building, either "Debug" or "Release."</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>Platform</td>
   <td>The operating system you are building for. Valid values are "Any CPU", "x86", and "x64".</td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/enumeration.jpeg"/></td>
   <td>RootNamespace</td>
   <td>The root namespace to use when you name an embedded resource. This namespace is part of the embedded resource
manifest name.</td>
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