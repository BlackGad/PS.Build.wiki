## Description
Add ability extend build with additional items.

## Definition
Type definition [page](https://github.com/BlackGad/PS.Build/blob/master/PS.Build/Services/IArtifactory.cs).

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