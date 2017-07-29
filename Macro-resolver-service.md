## Description
Macro resolver service helps to resolve different macro values in any string. User can define it's own macro handler or even replace existing.

## Macro format
Generic macro format is ```{key[.value][:format]}```
Every macro handler could have additional custom format elements.

## Built-in macro handlers
* [Explorer macro handler](https://github.com/BlackGad/PS.Build/wiki/Explorer-macro-handler)
* [Nuget explorer macro handler](https://github.com/BlackGad/PS.Build/wiki/Nuget-explorer-macro-handler)
* [Special directory macro handler](https://github.com/BlackGad/PS.Build/wiki/Special-directory-macro-handler)
* [Environment macro handler](https://github.com/BlackGad/PS.Build/wiki/Environment-macro-handler)
* [Time macro handler](https://github.com/BlackGad/PS.Build/wiki/Time-macro-handler)
* [Uid macro handler](https://github.com/BlackGad/PS.Build/wiki/Uid-macro-handler)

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

### IMacroHandler reference
Macro handler
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>ID</td>
   <td>Handler ID<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Order</td>
   <td>Handle order. Lower has higher priority.<br/>
        <b><i>Type : int</i></b>
   </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>CanHandle</td>
    <td>Called by macro service to determine ability to process input macro by this handler.
      <dl>
        <dt>key : string</dt>
        <dd>Macro key.</dd>
        <dt>value : string</dt>
        <dd>Macro value.</dd>
        <dt>formatting : string</dt>
        <dd>Result formatting.</dd>
        <dt>Returns : bool</dt>
        <dd>True if handler can process input macro; False otherwise.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Handle</td>
    <td>Process input macro. Called by macro after CanHandle returns true.
      <dl>
        <dt>key : string</dt>
        <dd>Macro key.</dd>
        <dt>value : string</dt>
        <dd>Macro value.</dd>
        <dt>formatting : string</dt>
        <dd>Result formatting.</dd>
        <dt>Returns : HandledMacro</dt>
        <dd>Process result.</dd>
      </dl>
    </td>
  </tr>
</table>

### HandledMacro reference
Macro handler handle result object.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>Result</td>
   <td>Successful result string<br/>
        <b><i>Type : string</i></b>
   </td>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>ValidationErrors</td>
   <td>Failed result errors<br/>
        <b><i>Type : ValidationResult[]</i></b>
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
Resolves adaptation source value with existing macro handlers
```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true)]
[Designer("PS.Build.Adaptation")]
public class AdaptationAttribute : Attribute
{
    private readonly string _source;

    #region Constructors

    public AdaptationAttribute(string source)
    {
        _source = source;
    }

    #endregion

    #region Members

    private void PreBuild(IServiceProvider provider)
    {
        var macroResolver = (IMacroResolver)provider.GetService(typeof(IMacroResolver));
        ValidationResult[] errors;
        Debug.WriteLine(macroResolver.Resolve(_source, out errors));
        if (errors == null) return;
        foreach (var error in errors)
        {
            Debug.WriteLine(error.ErrorMessage);
        }
    }

    #endregion
}
```