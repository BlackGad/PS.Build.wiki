## Description
Gets syntax node for syntax associated with current adaptation attribute.

## Definition
Type definition [page](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/Core/Portable/Syntax/SyntaxTree.cs).
sda
ads
asd

## Requirements
* [Microsoft.CodeAnalysis.CSharp](https://www.nuget.org/packages/Microsoft.CodeAnalysis.CSharp/) nuget package reference

## Key
```csharp
typeof(Microsoft.CodeAnalysis.SyntaxNode)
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
        var node = (SyntaxNode)provider.GetService(typeof(SyntaxNode));
        if (Debugger.IsAttached)
        {
            Debug.WriteLine(node.GetType().FullName);
        }
    }

    #endregion
}
```