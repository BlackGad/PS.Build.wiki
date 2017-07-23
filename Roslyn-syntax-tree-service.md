## Description
Gets syntax tree where current adaptation attribute was defined.

## Definition
Type definition [page](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/Core/Portable/Syntax/SyntaxTree.cs).

## Requirements
* [Microsoft.CodeAnalysis](https://www.nuget.org/packages/Microsoft.CodeAnalysis/) nuget package reference

## Key
```csharp
typeof(Microsoft.CodeAnalysis.SyntaxTree)
```

## Example
Prints syntax tree file source path
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members

    private void PreBuild(IServiceProvider provider)
    {
        var tree = (SyntaxTree)provider.GetService(typeof(SyntaxTree));
        if (Debugger.IsAttached)
        {
            Debug.WriteLine(tree.FilePath);
        }
    }

    #endregion
}
```