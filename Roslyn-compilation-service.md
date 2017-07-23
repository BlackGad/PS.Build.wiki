## Description
Gets CSharp compilation instance which was used to instantiate current adaptation attribute.

## Definition
Type definition [page](https://github.com/dotnet/roslyn/blob/5d080fe9b153d2849aab7d1e81f5e7c0632d7e98/src/Compilers/CSharp/Portable/Compilation/CSharpCompilation.cs).

## Requirements
* [Microsoft.CodeAnalysis.CSharp](https://www.nuget.org/packages/Microsoft.CodeAnalysis.CSharp/) nuget package reference

## Key
```csharp
typeof(Microsoft.CodeAnalysis.CSharp.CSharpCompilation)
```

## Example
Prints information about current compilation language and version
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members

    private void PreBuild(IServiceProvider provider)
    {
        var compilation = (CSharpCompilation)provider.GetService(typeof(CSharpCompilation));
        if (Debugger.IsAttached)
        {
            Debug.WriteLine(compilation.Language);
            Debug.WriteLine(compilation.LanguageVersion);
        }
    }

    #endregion
}
```