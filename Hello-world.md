* Create new [C# library](https://msdn.microsoft.com/en-us/library/f3cye135(v=vs.120).aspx) project. Name it **Library**
* Add reference to [PS.Build](https://www.nuget.org/packages/PS.Build/) nuget package to **Library** project.
* Define [adaptation attribute](https://github.com/BlackGad/PS.Build/wiki/Adaptation-attribute). 
* Define [PreBuild](https://github.com/BlackGad/PS.Build/wiki/PreBuild-method) or [PostBuild](https://github.com/BlackGad/PS.Build/wiki/PostBuild-method) method in it.
* Create new [C# console application](https://msdn.microsoft.com/en-us/library/0wc2kk78(v=vs.90).aspx) project. Name it **Application**
* Add reference to [PS.Build.Tasks](https://www.nuget.org/packages/PS.Build.Tasks/) nuget package to **Application** project.
* Use previosly defined in **Library** attribute in **Application** project.
* Compile project.

In output window you will see something like this:

```
Execute pre build adaptations:
Searching for compiled adaptation attributes
Found 1 adaptation attribute definitions
Analyzing syntax
Found 1 suspicious attributes
Creating Roslyn compilation
Analyzing semantic
Found 1 adaptation attribute usages
Executing discovered adaptations with pre build instructions
...
Processing adaptation artifacts content
...
Adding additional TaskItems to build
...
+ (Internal) c:\Projects\Library\Application\obj\Debug\_ArtifactCache.cache
```