Whole process starts from C# attribute definition

```csharp
[AttributeUsage(AttributeTargets.All)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    public AdaptationAttribute(int customConstructorArgument)
    {
    }

    public string CustomProperty { get; set; }
}
```

System will recognize attribute as adaptation attribute if it marked with **[[DesignerAttribute](https://msdn.microsoft.com/en-us/library/system.componentmodel.designerattribute(v=vs.110).aspx)("PS.Build.Adaptation")]** attribute.

## Limitations
* Attribute with [ValidOn](https://msdn.microsoft.com/en-us/library/system.attributeusageattribute.validon(v=vs.110).aspx) = [AttributeTargets.Class](https://msdn.microsoft.com/en-us/library/system.attributetargets(v=vs.110).aspx) or [AttributeTargets.Method](https://msdn.microsoft.com/en-us/library/system.attributetargets(v=vs.110).aspx) and [Inherited](https://msdn.microsoft.com/en-us/library/system.attributeusageattribute.inherited(v=vs.110).aspx) = true not supported.
* All constructor arguments and properties of [Type](https://msdn.microsoft.com/en-us/library/system.type(v=vs.110).aspx) type could not contain types which defined in analyzed assembly