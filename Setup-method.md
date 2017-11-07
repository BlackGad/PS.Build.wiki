## Signature
```csharp
static void Setup(IServiceProvider provider)
{
    //...
}
```
Any access modifier allowed
## Remarks
Method called before MSBuild compile target. 
## Available services
* [Logger service](https://github.com/BlackGad/PS.Build/wiki/Logger-service)
* [Explorer service](https://github.com/BlackGad/PS.Build/wiki/Explorer-service)
* [Nuget explorer service](https://github.com/BlackGad/PS.Build/wiki/Nuget-explorer-service)
* [Dynamic vault service](https://github.com/BlackGad/PS.Build/wiki/Dynamic-vault-service)
* [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service)