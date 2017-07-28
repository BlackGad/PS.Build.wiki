## Signature
```csharp
void PostBuild(IServiceProvider provider)
{
    //...
}
```
Any access modifier allowed
## Remarks
Method called after MSBuild compile target. 
## Available services
* [Logger service](https://github.com/BlackGad/PS.Build/wiki/Logger-service)
* [Explorer service](https://github.com/BlackGad/PS.Build/wiki/Explorer-service)
* [Nuget explorer service](https://github.com/BlackGad/PS.Build/wiki/Nuget-explorer-service)
* [Dynamic vault service](https://github.com/BlackGad/PS.Build/wiki/Dynamic-vault-service)
* [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service)
* [Roslyn compilation service](https://github.com/BlackGad/PS.Build/wiki/Roslyn-compilation-service)
* [Roslyn semantic model service](https://github.com/BlackGad/PS.Build/wiki/Roslyn-semantic-model-service)
* [Roslyn syntax tree service](https://github.com/BlackGad/PS.Build/wiki/Roslyn-syntax-tree-service)
* [Roslyn syntax node service](https://github.com/BlackGad/PS.Build/wiki/Roslyn-syntax-node-service)
