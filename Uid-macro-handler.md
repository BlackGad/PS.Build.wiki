## Description
Uid macro handler manages main uid manipulations.

## Technical information
* **ID**: uid
* **Order**: 100

## Format

Generic form: **```{uid.<option>[:format]}```**

Options:
* **new** - generate new uid
* **empty** - inprint empty uid

Available uid formats could be discovered [here](https://msdn.microsoft.com/en-us/library/97af8hh4(v=vs.110).aspx#Anchor_2).

#### Example:
Source | Result
-------|-------
**```"New uid: {uid.new:N}"```** | **```"New uid: 24F086851FC84B06B70B90246966570C"```**
**```"Empty uid: {uid.empty:N}"```** | **```"New uid: 00000000000000000000000000000000"```**

Key and value are case insensetive. Format is case sensetive.