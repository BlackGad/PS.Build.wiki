## Signature
```csharp
static void Setup(IServiceProvider provider)
{
    //...
}
```
Any access modifier allowed
## Remarks
Method called prior Pre build to setup adaptation specific logic.
*NOTE:* method is static and will be called only once. All inherited adaptations can implement their own Setup methods. Engine guaranties ordered calls by type hierarchy.
## Available services
* [Logger service](https://github.com/BlackGad/PS.Build/wiki/Logger-service)
* [Explorer service](https://github.com/BlackGad/PS.Build/wiki/Explorer-service)
* [Nuget explorer service](https://github.com/BlackGad/PS.Build/wiki/Nuget-explorer-service)
* [Dynamic vault service](https://github.com/BlackGad/PS.Build/wiki/Dynamic-vault-service)
* [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service)