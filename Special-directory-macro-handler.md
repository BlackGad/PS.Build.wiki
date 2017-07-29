## Description
These macros will be translated by the macro handler into corresponding Windows OS special folder values.

## Technical information
* **ID**: SpecialFolder
* **Order**: 100

## Format

Generic form: **```{sdir.<variable>[:format]}```**

The list of special folder variables could be discovered [here](https://msdn.microsoft.com/en-us/library/system.environment.specialfolder(v=vs.110).aspx).

#### Example:
Source | Result
-------|-------
**```"Admin tools: {sdir.AdminTools}"```** | **```"Admin tools: C:\Users\User\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Administrative Tools"```**

Key and value are case insensetive.