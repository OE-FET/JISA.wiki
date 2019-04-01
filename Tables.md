# Tables
One of the most obvious ways to display data is in the form of a table. `JISA` provides the means of doing this in a GUI in the form of the `Table` GUI element.
### Contents
1. [Creating a Table](#creating-a-table)
2. [Adding Data to a Table](#adding-data-to-a-table)
## Creating a Table
<p align="right"><a href="#tables">Top ↑</a></p>

To create a `Table` element you need simply instantiate a `Table` object:

**Java**
```java
Table table = new Table("Title");
```

**Python**
```python
table = Table("Title");
```
If you were to show this table element now:
```java
table.show();
```
you will see a blank box:

![](https://i.imgur.com/2VPtWeT.png)

this is because the table has no contents

## Adding Data to a Table
<p align="right"><a href="#tables">Top ↑</a></p>

The `Table` element is designed to display the contents of a `ResultTable` object. Thus, after creating a table you can make it show this data by use of:
```java
ResultTable results = new ResultList("Voltage", "Current");
table.watchList(results);
```
or by specifying the `ResultTable` upon instantiation like so:

**Java**
```java
ResultTable results = new ResultList("Voltage", "Current");
Table       table   = new Table("Title", results);
```
**Python**
```python
results = ResultList(["Voltage", "Current"])
table   = Table("Title", results)
```
this will result in the table's columns now being visible:

![](https://i.imgur.com/2oSzAhg.png)

Now the `Table` will show the live contents of the `ResultTable` object, automatically updating every time new data is added.

For example:

**Java**
```java
ResultTable data  = new ResultList("X", "Y");
Table       table = new Table("Example", data);

table.show();

for (double x : Util.makeLinearArray(0,10,11)) {
    data.addData(x, 10.0*x);
}
```
**Python**
```python
data  = ResultList(["X", "Y"])
table = Table("Example", data)

table.show()

for x in Util.makeLinearArray(0,10,11):
    data.addData([x, 10.0*x])

```
will result in:

![](https://i.imgur.com/cSMGMan.png)