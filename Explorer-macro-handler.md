## Description
Explorer macro handler is a bridge between [Explorer service](https://github.com/BlackGad/PS.Build/wiki/Explorer-service) and [Macro resolver service](https://github.com/BlackGad/PS.Build/wiki/Macro-resolver-service).

## Technical information
* **ID**: explorer
* **Order**: 100

## Format

Data | Pattern | Example | Result
-----|---------|---------|-------
[Build property](https://github.com/BlackGad/PS.Build/wiki/Explorer-service#buildproperty-reference) | **```{prop.<BuildProperty>}```** | **```"Platform: {prop.configuration}"```** | **```"Platform: Release"```** or **```"Platform: Debug"```**
[Build directory](https://github.com/BlackGad/PS.Build/wiki/Explorer-service#builddirectory-reference) | **```{dir.<BuildDirectory>}```** | **```"Directory: {prop.solution}"```** | **```"Directory: c:\Solution\"```** 

All values are case insensetive.