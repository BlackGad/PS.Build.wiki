## Description
These macros will be translated by the macro handler into corresponding Windows OS environment variable values.

## Technical information
* **ID**: env
* **Order**: 100

## Format

Generic form: **```{env.<variable>[:format]}```**

The list of environment variables could be discovered [here](https://ss64.com/nt/syntax-variables.html).

#### Example:
Source | Result
-------|-------
**```"Hovedrive: {env.HOMEDRIVE}"```** | **```"Hovedrive: c:"```**

Key and value are case insensetive.