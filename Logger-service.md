## Description
Logger service allow produce and manage MSBuild logs for your adaptation.

## Requirements
* [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package reference

## Key
```csharp
typeof(PS.Build.Services.ILogger)
```

## Definition
Common interface
```csharp
public interface ILogger
{
    #region Members

    void Critical(string message);
    void Debug(string message);
    void Error(string message);
    void Info(string message);
    void Warn(string message);

    #endregion
}
```

Any **Critical** and **Error** message will fail build process on [PreBuildAdaptationExecutionTask](https://github.com/BlackGad/PS.Build/blob/master/PS.Build.Tasks/Tasks/PreBuildAdaptationExecutionTask.cs) exit.

**Warning** will produce warning message in your build process.

**Debug** messages visible only in **Detailed** and **Diagnostic** MSBuild log level.

## Example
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