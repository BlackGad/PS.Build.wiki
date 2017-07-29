## Description
These macros will be translated by the macro handler into corresponding Windows OS environment variable values.

## Technical information
* **ID**: environment
* **Order**: 100

## Format

Generic form: **```{env.<variable>[:format]}```**

The list of environment variables could be discovered [here](https://ss64.com/nt/syntax-variables.html).

#### Example:
Source | Result
-------|-------
**```{env.HOMEDRIVE}```** | **```c:```**

Key and value are case insensetive.