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

**format** - available for **version** option relative to [Version.ToString()](https://msdn.microsoft.com/en-us/library/bff8h2e1(v=vs.110).aspx) method
### Examples
Source	|  Result
--------|--------
**```"{nuget.Newtonsoft.Json}"```** | **```"c:\solution\packages\Newtonsoft.Json.10.0.3\"```**
**```"{nuget.Newtonsoft.Json@dir}"```** | **```"c:\solution\packages\Newtonsoft.Json.10.0.3\"```**
**```"{nuget.Newtonsoft.Json@ver}"```** | **```"10.0.3"```**
**```"{nuget.Newtonsoft.Json@ver:2}"```** | **```"10.0"```**
**```"{nuget.Newtonsoft.Json@id}"```** | **```"Newtonsoft.Json"```**

All values are case insensetive.