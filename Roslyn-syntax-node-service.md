## Description
Gets syntax node for syntax associated with current adaptation attribute.

## Definition
* If attribute target was **Assembly** node type will be [CompilationUnitSyntax](http://www.coderesx.com/roslyn/html/3FB4C78A.htm)
* If attribute target was **Module** node type will be [CompilationUnitSyntax](http://www.coderesx.com/roslyn/html/3FB4C78A.htm)
* If attribute target was **Delegate** node type will be [DelegateDeclarationSyntax](http://www.coderesx.com/roslyn/html/73E52C66.htm)
* If attribute target was **Class** node type will be [ClassDeclarationSyntax](http://www.coderesx.com/roslyn/html/6386F85F.htm)
* If attribute target was **Field** node type will be [FieldDeclarationSyntax](http://www.coderesx.com/roslyn/html/7687CA09.htm)
* If attribute target was **Constructor** node type will be [ConstructorDeclarationSyntax](http://www.coderesx.com/roslyn/html/68FDC0CC.htm)
* If attribute target was **Property** node type will be [PropertyDeclarationSyntax](http://www.coderesx.com/roslyn/html/1B7EA942.htm)
* If attribute target was **Event** node type will be [EventFieldDeclarationSyntax](http://www.coderesx.com/roslyn/html/DC7CA883.htm)
* If attribute target was **Custom event** node type will be [EventDeclarationSyntax](http://www.coderesx.com/roslyn/html/4D3BE18.htm)
* If attribute target was **Method** node type will be [MethodDeclarationSyntax](http://www.coderesx.com/roslyn/html/7D384259.htm)
* If attribute target was **ReturnValue** node type will be [MethodDeclarationSyntax](http://www.coderesx.com/roslyn/html/7D384259.htm)
* If attribute target was **GenericParameter** node type will be [TypeParameterSyntax](http://www.coderesx.com/roslyn/html/878D40D5.htm)
* If attribute target was **Parameter** node type will be [ParameterSyntax](http://www.coderesx.com/roslyn/html/AEDAC3B1.htms)
* If attribute target was **Enum** node type will be [EnumDeclarationSyntax](http://www.coderesx.com/roslyn/html/29A10857.htm)
* If attribute target was **Interface** node type will be [InterfaceDeclarationSyntax](http://www.coderesx.com/roslyn/html/5E368557.htm)
* If attribute target was **Struct** node type will be [StructDeclarationSyntax](http://www.coderesx.com/roslyn/html/D5D313BB.htm)
* If attribute target was **Enum member** node type will be [EnumMemberDeclarationSyntax](http://www.coderesx.com/roslyn/html/37BC7345.htm)
* If attribute target was **Event property** node type will be [EventDeclarationSyntax](http://www.coderesx.com/roslyn/html/4D3BE18.htm)
* If attribute target was **Indexer property** node type will be [IndexerDeclarationSyntax](http://www.coderesx.com/roslyn/html/4A80B83.htm)
* If attribute target was **Property accessor** node type will be [AccessorDeclarationSyntax](http://www.coderesx.com/roslyn/html/79847D91.htm)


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