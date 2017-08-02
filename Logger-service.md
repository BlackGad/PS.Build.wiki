## Description
Logger service allow produce MSBuild logs.

### ILogger reference
Logger provider service.
<table>
  <tr>
    <th width="45"></th>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
   <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/property.jpeg"/></td>
   <td>HasErrors</td>
   <td>Gets a value that indicates whether the task has logged any errors through this logger. Scoped by your adaptation call.<br/>
        <b><i>Type : bool</i></b>
   </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Critical</td>
    <td>Log critical error. Break MSBuild build process on task end. Will produce error to build output.
      <dl>
        <dt>message : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Debug</td>
    <td>Log debug message. Message is visible only for detailed and diagnostic log level.
      <dl>
        <dt>message : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Error</td>
    <td>Log generic error. Break MSBuild build process on task end. Will produce error to build output.
      <dl>
        <dt>message : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>IndentMessages</td>
    <td>Adds indent to Info and Debug messages after call. Removes indent after Dispose.
      <dl>
        <dt>Returns : IDisposable</dt>
        <dd>Indent controller.</dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Info</td>
    <td>Log generic build output message.
      <dl>
        <dt>message : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg"/></td>
    <td>Warn</td>
    <td>Log warning. Will produce warning to build output.
      <dl>
        <dt>message : string</dt>
        <dd></dd>
      </dl>
    </td>
  </tr>
</table>


## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.ILogger)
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
        var logger = (ILogger)provider.GetService(typeof(ILogger));
        logger.Debug("Debug from adaptation");
        try
        {
            using(logger.IndentMessages())
            {
                logger.Info("Info from adaptation");
                logger.Warn("Warning from adaptation");
                throw new Exception("Error from adaptation");
            }
        }
        catch (Exception e)
        {
            logger.Error(e.GetBaseException().Message);
            Debugger.WriteLine(logger.HasErrors);
        }
    }

    #endregion
}
```