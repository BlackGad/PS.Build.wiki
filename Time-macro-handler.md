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
**```"Current time: {time.now:MM/dd/yy H:mm:ss zzz}"```** | **```"Current time: 06/10/11 15:24:16 +00:00"```**
**```"Current UTC time: {time.now:u}"```** | **```"Current UTC time: 2017-07-29 23:59:59Z"```**

Key and value are case insensetive. Format is case sensetive.