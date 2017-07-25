## Description
Add ability extend build with additional items.

### IArtifactory reference
Artifactory service interface. Used to interact with MSBuild project on PreBuild action.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Artifact</td>
    <td>Declare additional artifact MSBuild Item that will be included to build process before compilation.
      <dl>
        <dt>path : string</dt>
        <dd>Path to file</dd>
        <dt>type : BuildItem</dt>
        <dd>MSBuild item type</dd>
        <dt>Returns : IArtifactBuilder</dt>
        <dd>Fluent artifact item builder</dd>
      </dl>
    </td>
  </tr>
</table>

### IArtifactBuilder reference
Fluent MSBuild item artifact builder.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Content</td>
    <td>Define dynamic item content factory.
      <dl>
        <dt>contentFactory : Func&lt;byte[]&gt;</dt>
        <dd>Content factory.</dd>
        <dt>Returns : IArtifactBuilder</dt>
        <dd>Fluent provider.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Dependencies</td>
    <td>Specify item content dependencies. If dependencies were changed beetwen compilations content will be regenerated.
      <dl>
        <dt>Returns : IArtifactDependenciesBuilder</dt>
        <dd>Artifact dependency fluent provider.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Metadata</td>
    <td>Add MSBuild item metadata.
      <dl>
        <dt>type : string</dt>
        <dd>Metadata type.</dd>
        <dt>value : string</dt>
        <dd>Metadata value.</dd>
        <dt>Returns : IArtifactBuilder</dt>
        <dd>Fluent provider.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Permanent</td>
    <td>Mark MSBuild item as permanent. This is basically means that artifact will not be cleaned up while project clean
phase.
      <dl>
        <dt>Returns : IArtifactBuilder</dt>
        <dd>Fluent provider.</dd>
      </dl>
    </td>
  </tr>
</table>

### IArtifactDependenciesBuilder reference
Fluent MSBuild item content dependency builder.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>FileDependency</td>
    <td>Add file as dependency. File modified time will be analyzed.
      <dl>
        <dt>path : string</dt>
        <dd>File path.</dd>
        <dt>Returns : IArtifactDependenciesBuilder</dt>
        <dd>Fluent provider.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>TagDependency</td>
    <td>Add custom tag as dependency. Hash code from tag will be analyzed.
      <dl>
        <dt>tag : string</dt>
        <dd>Custom string variable.</dd>
        <dt>Returns : IArtifactDependenciesBuilder</dt>
        <dd>Fluent provider.</dd>
      </dl>
    </td>
  </tr>
</table>

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.IArtifactory)
```

## Example
Adds permanent compile item to build with configurable class name.

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    private readonly string _className;

    #region Constructors

    public AdaptationAttribute(string className)
    {
        if (className == null) throw new ArgumentNullException(nameof(className));
        _className = className;
    }

    #endregion

    #region Members

    private void PreBuild(IServiceProvider provider)
    {
        var artifactory = (IArtifactory)provider.GetService(typeof(IArtifactory));
        artifactory.Artifact(@"c:\temp\" + _className + ".cs", BuildItem.Compile)
                   .Content(() => Encoding.UTF8.GetBytes("namespace Test { class " + _className + "{} }"))
                   .Permanent()
                   .Dependencies()
                   .TagDependency(_className);
    }

    #endregion
}
```