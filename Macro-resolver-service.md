## Description
Macro resolver service helps to resolve different macro values in any string.

### IMacroResolver reference
Macro resolver service. Add possibility to resolve macro in strings.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Register</td>
    <td>Register macro handler.
      <dl>
        <dt>handler : IMacroHandler</dt>
        <dd>Processor that could handle some of input macro</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Resolve</td>
    <td>Resolve input string macro
      <dl>
        <dt>source : string</dt>
        <dd>Source string</dd>
        <dt>Out errors : ValidationResult[]</dt>
        <dd>The errors that occurred during the input string processing</dd>
        <dt>Returns : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
</table>

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.IMacroResolver)
```

## Example
Shows all kinds of message log
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    #region Members
    
    private void PreBuild(IServiceProvider provider)
    {
        var macroResolver = (IMacroResolver)provider.GetService(typeof(IMacroResolver));
        ValidationResult[] errors;
        Debug.WriteLine(macroResolver.Resolve(source, out errors));
        if (errors == null) return;
        foreach (var error in errors)
        {
            Debug.WriteLine(error.ErrorMessage);
        }
    }
    
    #endregion
}
```