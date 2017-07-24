## Description
Logger service allow produce and manage MSBuild logs for your adaptation.

Any **Critical** and **Error** message will fail build process on [PreBuildAdaptationExecutionTask](https://github.com/BlackGad/PS.Build/blob/master/PS.Build.Tasks/Tasks/PreBuildAdaptationExecutionTask.cs) or [PostBuildAdaptationExecutionTask](https://github.com/BlackGad/PS.Build/blob/master/PS.Build.Tasks/Tasks/PostBuildAdaptationExecutionTask.cs) exit.

**Warning** will produce warning message in your build process.

**Debug** messages visible only in **Detailed** and **Diagnostic** MSBuild log level.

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