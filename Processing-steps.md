1.	[PreBuildAdaptationExecutionTask](https://github.com/BlackGad/PS.Build/blob/master/PS.Build.Tasks/Tasks/PreBuildAdaptationExecutionTask.cs) depends from [ResolveReferences](https://stackoverflow.com/questions/29231077/what-exactly-does-the-target-resolvereferences-does-in-msbuild) target so has as input paths to all assembly references (compiled libraries)
2.	References scan for adaptation attributes definitions
3.	Assembly source code analysis for adaptation attributes usages (fast [syntax tree analysis](https://github.com/dotnet/roslyn/wiki/Getting-Started-C%23-Syntax-Analysis))
4.	If there is no suspicious attributes task break processing.
5.	Otherwise suspicious attributes [semantic analysis](https://github.com/dotnet/roslyn/wiki/Getting-Started-C%23-Semantic-Analysis).
6. 	Call all static [Setup](https://github.com/BlackGad/PS.Build/wiki/Setup-method) methods
7.	Attributes instantiating
8.	All [PreBuild](https://github.com/BlackGad/PS.Build/wiki/PreBuild-method) methods definition call.
9.	Artifactory artifacts content generation analysis
10.	Extend MSBuild with additional items
11.	Code compilation
12.	[PostBuildAdaptationExecutionTask](https://github.com/BlackGad/PS.Build/blob/master/PS.Build.Tasks/Tasks/PostBuildAdaptationExecutionTask.cs) execution after code compilation
13.	All [PostBuild](https://github.com/BlackGad/PS.Build/wiki/PostBuild-method) methods definition call in attributes instances instantiated in 6 step