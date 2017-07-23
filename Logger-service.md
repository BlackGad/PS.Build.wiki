## Description
Logger service allow produce and manage MSBuild logs for your adaptation.

## Key
```csharp
typeof(PS.Build.Services.ILogger)
```

## Definition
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

Any **Critical** and **Error** messages will brake build process.

**Warning** will produce warning message in your build process.

**Debug** messages visible only in **Detailed** and **Diagnostic** MSBuild log level.

