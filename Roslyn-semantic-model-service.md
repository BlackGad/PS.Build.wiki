## Description
Gets Semantic model for syntax tree where current adaptation attribute was defined.

## Definition
Type definition [page](https://github.com/dotnet/roslyn/blob/d4dab355b96955aca5b4b0ebf6282575fad78ba8/src/Compilers/Core/Portable/Compilation/SemanticModel.cs).

## Requirements
* [Microsoft.CodeAnalysis](https://www.nuget.org/packages/Microsoft.CodeAnalysis/) nuget package reference

## Key
```csharp
typeof(Microsoft.CodeAnalysis.SemanticModel)
```

## Example
Prints information about current semantic model language
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members

    private void PreBuild(IServiceProvider provider)
    {
        var model = (SemanticModel)provider.GetService(typeof(SemanticModel));
        if (Debugger.IsAttached)
        {
            Debug.WriteLine(model.Language);
        }
    }

    #endregion
}
```