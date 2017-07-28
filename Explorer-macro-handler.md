## Description
Explorer macro handler is a bridge between [Explorer service](https://github.com/BlackGad/PS.Build/wiki/Explorer-service) and [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service).

## Technical information
* **ID**: explorer
* **Order**: 100

## Format
To resolve any defined explorer [BuildProperty](https://github.com/BlackGad/PS.Build/wiki/Explorer-service#buildproperty-reference) use: **```{prop.<BuildProperty enumeration value>}```**
#### Example:
Source **```"Platform: {prop.configuration}"```** will be resolved to **```"Platform: Release"```** in release build and **```"Platform: Debug"```** in debug

[BuildDirectory](https://github.com/BlackGad/PS.Build/wiki/Explorer-service#builddirectory-reference) could be resolved with: **```{dir.<BuildDirectory enumeration value>}```**
#### Example:
Source **```"Solution directory: {prop.solution}"```** will be resolved to **```"Solution directory: c:\Projects\Solution\"```** when solution located in c:\Projects\Solution\ folder.

All values are case insensetive.