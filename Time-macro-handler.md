## Description
Time macro handler manages main time manipulations.

## Technical information
* **ID**: time
* **Order**: 100

## Format

Generic form: **```{time.<option>[:format]}```**

Options:
* **now** - gets current time

Available time formatting could be discovered [here](https://msdn.microsoft.com/en-us/library/bb351892(v=vs.110).aspx#Anchor_2).

#### Example:
Source	|  Result
--------|--------
**```{time.now:MM/dd/yy H:mm:ss zzz}```** | **```06/10/11 15:24:16 +03:00```**
**```{time.now:u}```** | **```2017-07-29 23:59:59Z```**

Key and value are case insensetive. Format is case sensetive.