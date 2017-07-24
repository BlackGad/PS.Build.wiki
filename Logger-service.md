## Description
Logger service allow produce and manage MSBuild logs for your adaptation.
### Methods
![alt text][holder] ![alt text][holder] | Name      |Description
--------------------|-----------|-----------
![alt text][method] | *Debug*   | Log debug message. Message is visible only in **Detailed** and **Diagnostic** MSBuild log level.
![alt text][method] | *Info*    | Log generic build output message.
![alt text][method] | *Warn*    | Log warning. Will produce warning to build output.
![alt text][method] | *Info*    | Log generic build output message.
![alt text][method] | *Error*   | Log generic error. Break MSBuild build process on task end. Will produce error to build output.
![alt text][method] |*Critical* |Log debug message. Message is visible only for detailed and diagnostic log level.

## Definition
Type definition [page](https://github.com/BlackGad/PS.Build/blob/master/PS.Build/Services/ILogger.cs).

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.ILogger)
```

## Example
Shows all kinds of message logging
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
            logger.Info("Info from adaptation");
            logger.Warn("Warning from adaptation");
            throw new Exception("Error from adaptation");
        }
        catch (Exception e)
        {
            logger.Error(e.GetBaseException().Message);
        }
    }
    
    #endregion
}
```

[method]: https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/method.jpeg
[holder]: https://raw.githubusercontent.com/BlackGad/PS.Build/master/.Assets/Placeholder.png