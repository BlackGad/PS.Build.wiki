## Description
Gets syntax node for syntax associated with current adaptation attribute.

## Definition
* If attribute target was **Assembly** node type will be [CompilationUnitSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/CompilationUnitSyntax.cs)
* If attribute target was **Module** node type will be [CompilationUnitSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/CompilationUnitSyntax.cs)
* If attribute target was **Delegate** node type will be [DelegateDeclarationSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/DelegateDeclarationSyntax.cs)
* If attribute target was **Class** node type will be [ClassDeclarationSyntax]
* If attribute target was **Field** node type will be [FieldDeclarationSyntax]
* If attribute target was **Constructor** node type will be [ConstructorDeclarationSyntax]
* If attribute target was **Property** node type will be [PropertyDeclarationSyntax]
* If attribute target was **Event** node type will be [EventFieldDeclarationSyntax]
* If attribute target was **Method** node type will be [MethodDeclarationSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/MethodDeclarationSyntax.cs)
* If attribute target was **ReturnValue** node type will be [MethodDeclarationSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/MethodDeclarationSyntax.cs)
* If attribute target was **GenericParameter** node type will be [TypeParameterSyntax]
* If attribute target was **Parameter** node type will be [ParameterSyntax](https://github.com/dotnet/roslyn/blob/614299ff83da9959fa07131c6d0ffbc58873b6ae/src/Compilers/CSharp/Portable/Syntax/ParameterSyntax.cs)
* If attribute target was **Enum** node type will be [EnumDeclarationSyntax]
* If attribute target was **Interface** node type will be [InterfaceDeclarationSyntax]
* If attribute target was **Struct** node type will be [StructDeclarationSyntax]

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