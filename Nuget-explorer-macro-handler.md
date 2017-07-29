## Description
Nuget explorer macro handler is a bridge between [Nuget explorer service](https://github.com/BlackGad/PS.Build/wiki/Nuget-explorer-service) and [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service).

## Technical information
* **ID**: nugetexplorer
* **Order**: 100

## Format

Generic form: **```{nuget.<packageID>[@option][:format]}```**
**packageID** - id of nuget package
Options:
* **dir** - package folder
* **ver** - package version
* **id** - package id
**Format** - available for **version** option relative to [Version.ToString()](https://msdn.microsoft.com/en-us/library/bff8h2e1(v=vs.110).aspx) method

All values are case insensetive.