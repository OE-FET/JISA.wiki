![](https://i.imgur.com/EWMAmho.png)

# Handling Results with `ResultTable`

In `JISA`, experimental data can be recorded in structures each known as a `ResultTable`. In essence, a `ResultTable` object represents a table of results. They are created with a fixed number of columns, each with its own title and unit to which data are added, row by row. They can then be used to quickly output your recorded data in CSV format or be given to various GUI elements to graphically live-display your data.

The name `ResultTable` is an umbrella term that covers all the different types of objects that behave in this way. Current in `JISA` there are two types of `ResultTable` that you can create and use:

-   `ResultList` - Holds data in memory
-   `ResultStream` - Writes data directly to a CSV file without holding in memory

Since they both `ResultTable` objects, they seem to work in exactly the same way from an "outside" perspective, despite that internally the way they store the data is completely different.

### Contents

1.  [Creating a `ResultTable`](#creating-a-resulttable)
2.  [Adding Data](#adding-data)
3.  [Accessing Data](#accessing-data)
4.  [Outputting Data](#outputting-data)
5.  [Automatic Columns](#automatic-columns)
6.  [Filtering Data](#filtering-data)
7.  [Matrices](#matrices)
8.  [Loading from File](#loading-from-file)

## Creating a `ResultTable`

<p align="right"><a href="#contents">Top ↑</a></p>

If we want to store our results in memory, then we only need to create a `ResultList` object. All you need to do is specify the columns you want it to contain using `Col` objects like so:

**Java**

```java
ResultTable rList = new ResultList(
  new Col("Voltage", "V"),      // Voltage with units: V
  new Col("Current", "A"),      // Current with units: A
  new Col("Frequency", "Hz")    // Frequency with units: Hz
);
```

**Kotlin**

```kotlin
val rList = ResultList(
  Col("Voltage", "V"),      // Voltage with units: V
  Col("Current", "A"),      // Current with units: A
  Col("Frequency", "Hz")    // Frequency with units: Hz
)
```

**Python**

```python
rList = ResultList([
  Col("Voltage", "V"),      # Voltage with units: V
  Col("Current", "A"),      # Current with units: A
  Col("Frequency", "Hz")    # Frequency with units: Hz
])
```

In effect, we have just created the following blank table (in memory), ready for adding data to:

| Voltage [V] | Current [A] | Frequency [Hz] |
| ----------- | ----------- | -------------- |
| ...         | ...         | ...            |

However, if we are expecting to be dealing with a large amount of data (ie so much that we might run out of memory), or if we want every data-point to be committed to permanent storage as soon as it is taken, then we will want to create a `ResultStream` instead. This is done almost the same way except that you need to specify the name of the file you want to write to:

**Java**

```java
ResultTable rStream = new ResultStream(
  "/path/to/file.csv",
  new Col("Voltage", "V"),      // Voltage with units: V
  new Col("Current", "A"),      // Current with units: A
  new Col("Frequency", "Hz")    // Frequency with units: Hz
);
```

**Kotlin**

```kotlin
val rStream = ResultStream(
  "/path/to/file.csv",
  Col("Voltage", "V"),      // Voltage with units: V
  Col("Current", "A"),      // Current with units: A
  Col("Frequency", "Hz")    // Frequency with units: Hz
)
```

**Python**

```python
rStream = ResultStream(
  "/path/to/file.csv", [
  Col("Voltage", "V"),      # Voltage with units: V
  Col("Current", "A"),      # Current with units: A
  Col("Frequency", "Hz")    # Frequency with units: Hz
])
```

Alternatively, if you don't want to specify any units you can just give the column names instead of `Col` objects like so:

**Java**

```java
ResultTable rList   = new ResultList("Voltage", "Current", "Frequency");
ResultTable rStream = new ResultStream("file.csv", "Voltage", "Current", "Freuquency");
```

**Kotlin**

```kotlin
val rList   = ResultList("Voltage", "Current", "Frequency")
val rStream = ResultStream("file.csv", "Voltage", "Current", "Freuquency")
```

**Python**

```python
rList   = ResultList(["Voltage", "Current", "Frequency"])
rStream = ResultStream("file.csv", ["Voltage", "Current", "Freuquency"])
```

It is important to remember the order that you specified these columns and that if we need to refer to one of them by number, we start counting at zero. In our example we have the following:

| Column No. | Column Name | Column Units |
| ---------- | ----------- | ------------ |
| **0**      | Voltage     | V            |
| **1**      | Current     | A            |
| **2**      | Frequency   | Hz           |

## Adding Data

<p align="right"><a href="#contents">Top ↑</a></p>

After creating a `ResultTable`, you can add data to it one row at a time by use of the `addData(...)` method. Taking our example from the previous section:

```kotlin
val rList = ResultList(
  Col("Voltage", "V"),      // Voltage with units: V
  Col("Current", "A"),      // Current with units: A
  Col("Frequency", "Hz")    // Frequency with units: Hz
)
```

Then we can add data by calling `addData(...)` on `rList` and specifying the columns values in the correct order:

```java
rList.addData(voltageValue, currentValue, frequencyValue);
```

For example, if we did the following:

```java
rList.addData(1.0, 5.2, 11.2);
rList.addData(4.2, 7.8, 1.1);
rList.addData(2.5, 3.2, 8.9);
rList.addData(13.2, 4.4, 5.3);
```

Then our `ResultTable` now looks like:

| Voltage [V] | Current [A] | Frequency [Hz] |
| ----------- | ----------- | -------------- |
| 1.0         | 5.2         | 11.2           |
| 4.2         | 7.8         | 1.1            |
| 2.5         | 3.2         | 8.9            |
| 13.2        | 4.4         | 5.3            |

As an example let's say we're sweeping voltage on an SMU:

**Java**

```java
ResultTable rList = new ResultList(new Col("Voltage", "V"), new Col("Current", "A"));
...
for (double v : voltages) {
  smu.setVoltage(v);
  rList.addData(smu.getVoltage(), smu.getCurrent());
}

```

**Kotlin**

```kotlin
val rList = ResultList(Col("Voltage", "V"), Col("Current", "A"))
...
for (v in voltages) {
  smu.voltage = v
  rList.addData(smu.voltage, smu.current)
}

```

**Python**

```python
rList = ResultList([Col("Voltage", "V"), Col("Current", "A")])
...
for v in voltages:
  smu.setVoltage(v)
  rList.addData([smu.getVoltage(), smu.getCurrent()])

```

In the above example, if each voltage value that we set the SMU to source, we record a voltage and current measurement in `rList`.

## Accessing Data

<p align="right"><a href="#contents">Top ↑</a></p>

All `ResultTable` objects are iterable, which means you can loop over them. On each iteration, they will yield a `Result` object that represents a single row of data. You can get the value of each column from a `Result` by use of `get(...)`:

**Java**

```java
ResultTable results = new ResultList("Voltage", "Current", "Temperature");

for (Result row : results) {
    double voltage     = row.get(0);
    double current     = row.get(1);
    double temperature = row.get(2);
}
```

**Kotlin**

```kotlin
val results = ResultList("Voltage", "Current", "Temperature")

for (row in results) {
    val voltage     = row.get(0)
    val current     = row.get(1)
    val temperature = row.get(2)
}
```

**Python**

```python
results = ResultList(["Voltage", "Current", "Temperature"])

for row in results:
    voltage     = row.get(0)
    current     = row.get(1)
    temperature = row.get(2)
```

Remember that columns numbers start at 0, not 1, so  the first column is `0` and the second is `1` and so forth.

## Outputting Data

<p align="right"><a href="#contents">Top ↑</a></p>

The main advantage to using a `ResultTable` object to store you data, as opposed to just a plain-old array, is that it provides convenient methods of outputting your data both to the terminal and to file. For instance, you can display the data in an ASCII table by using the `outputTable()` method like so:

```java
results.outputTable();
```

This will result in something like the following being output to the terminal:

    +==============+==============+
    | Voltage [V]  | Current [A]  |
    +==============+==============+
    | 0.000000     | 0.000000     |
    +--------------+--------------+
    | 1.000000     | 0.002612     |
    +--------------+--------------+
    | 2.000000     | 0.004588     |
    +--------------+--------------+
    | 3.000000     | 0.008074     |
    +--------------+--------------+
    | 4.000000     | 0.011887     |
    +--------------+--------------+
    | 5.000000     | 0.012369     |
    +--------------+--------------+
    | 6.000000     | 0.021133     |
    +--------------+--------------+
    | 7.000000     | 0.013173     |
    +--------------+--------------+
    | 8.000000     | 0.016234     |
    +--------------+--------------+
    | 9.000000     | 0.026487     |
    +--------------+--------------+
    | 10.000000    | 0.024382     |
    +--------------+--------------+

To output as CSV, use `output(...)`:

```java
results.output();
```

In either case, simply specify a file-name to output to a file instead of the terminal:

```java
results.output("data.csv");
results.outputTable("data-table.txt");
```

## Automatic Columns

<p align="right"><a href="#contents">Top ↑</a></p>

You can specify columns that will automatically compute their value based on other columns. To do this, you need to use the `Col` version of the constructor, ie:

```java
ResultTable rTable = new ResultList(
    new Col("Name", "Unit"),
    new Col("Name", "Unit"),
    ...
);
```

To specify a column as automatic, add a lambda expression to the end of its `Col` constructor like so:

```java
new Col("Name", "Unit", (r) -> r.get(0) * r.get(1))
```

For example:

```java
ResultTable rTable = new ResultList(
    new Col("Voltage", "V"),
    new Col("Current", "A"),
    new Col("Power", "W", (r) -> r.get(0) * r.get(1)),
    new Col("Resistance", "Ohms", (r) -> r.get(0) / r.get(1))
);
```

When adding data to your `ResultTable`, simply omit the columns that are automatic:

```java
rTable.addData(smu.getVoltage(), smu.getCurrent());
```

**Kotlin**

```kotlin
var rTable = ResultList(
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Power", "W") { r -> r.get(0) * r.get(1) },
    Col("Resistance", "Ohms") { r -> r.get(0) / r.get(1) }
)
```

**Python**

```python
rTable = ResultList([
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Power", "W", lambda r: r.get(0) * r.get(1)),
    Col("Resistance", "Ohms", lambda r: r.get(0) / r.get(1))
])
```

## Filtering Data

<p align="right"><a href="#contents">Top ↑</a></p>

You can create a new `ResultTable` object that will only show a sub-set of the data in the original based on a filter. This is done by using the `filtered(...)` method. For example, to only show rows where the first columns is less than 5.0:

**Java**

```java
ResultTable filtered = results.filtered(r -> r.get(0) < 5.0);
```

**Kotlin**

```kotlin
val filtered = results.filtered { r -> r.get(0) < 5.0 }
```

**Python**

```python
filtered = results.filtered(lambda r : r.get(0) < 5.0)
```

This filtered list will track changes in the original list, so any new elements that match this filter will automatically appear in this filtered list.

## Matrices

<p align="right"><a href="#contents">Top ↑</a></p>

You can convert a `ResultTable` into a `Matrix` object easily by use of the `toMatrix()` method. This will then allow you to perform all sorts of mathematical operations on your data.

**Java**

```java
Matrix data = results.toMatrix();
```

**Kotlin**

```kotlin
val data = results.toMatrix()
```

**Python**

```python
data = results.toMatrix()
```

You can also extract specific columns or rows as a `Matrix` using the `getRows(...)` and `getColumns(...)` methods. Just specify the columns/rows you want as arguments. For example, if we only want columns (or rows) 0, 3 and 6:

**Java**

```java
// All rows but only columns 0, 3 and 6
Matrix subDataCols = results.getColumns(0, 3, 6);

// All columns but only rows 0, 3 and 6
Matrix subDataRows = results.getRows(0, 3, 6);
```

**Kotlin**

```kotlin
// All rows but only columns 0, 3 and 6
val subDataCols = results.getColumns(0, 3, 6)

// All columns but only rows 0, 3 and 6
val subDataRows = results.getRows(0, 3, 6)
```

**Python**

```python
# All rows but only columns 0, 3 and 6
subDataCols = results.getColumns([0, 3, 6])

# All columns but only rows 0, 3 and 6
subDataRows = results.getRows([0, 3, 6])
```

## Loading from File

<p align="right"><a href="#contents">Top ↑</a></p>

Any `ResultStream` backing-file or `ResultList` output-file can be loaded back as a `ResultTable` object by using either `ResultList.loadFile(...)` or `ResultStream.loadFile(...)`:

**Java**

```java
ResultStream previousLive = ResultStream.loadFile("results.csv");
ResultList   previousCopy = ResultList.loadFile("results.csv");
```

**Kotlin**

```kotlin
val previousLive = ResultStream.loadFile("results.csv")
val previousCopy = ResultList.loadFile("results.csv")
```

**Python**

```python
previousLive = ResultStream.loadFile("results.csv")
previousCopy = ResultList.loadFile("results.csv")
```

Loading it in as a `ResultStream` will use the already existing file as its backing-file, so any changes made to the `ResultStream` (ie using `addData(...)` or `removeRow(...)` etc) will be immediately written to the file. Loading it as a `ResultList`, however, will load a copy into memory and only overwrite the existing file if you decide to call `output(...)` on it specifying the same file.

This feature is intended largely for recalling previous experimental data, should you want to implement some sort of logging feature in your program. For instance, we can load in some old data and show it as a plot:

**Java**

```java
ResultList oldData = ResultList.loadFile("data.csv");
Plot       plot    = new Plot("Old Data");
Series     series  = plot.createSeries().watch(oldData, 0, 1).split(2);

plot.show();
```

**Kotlin**

```kotlin
val oldData = ResultList.loadFile("data.csv")
val plot    = Plot("Old Data")
val series  = plot.createSeries().watch(oldData, 0, 1).split(2)

plot.show()
```

**Python**

```python
oldData = ResultList.loadFile("data.csv")
plot    = Plot("Old Data")
series  = plot.createSeries().watch(oldData, 0, 1).split(2)

plot.show()
```

Assuming `data.csv` looks like this:

```
SD Voltage [V],SD Current [A],SG Voltage [V]
0.0, 0.0, 0.0
1.0, 1.0E-3, 0.0
2.0, 2.0E-3, 0.0
3.0, 3.0E-3, 0.0
4.0, 4.0E-3, 0.0
5.0, 5.0E-3, 0.0
0.0, 0.0, 1.0
1.0, 2.0E-3, 1.0
2.0, 4.0E-3, 1.0
3.0, 6.0E-3, 1.0
4.0, 8.0E-3, 1.0
5.0, 10.0E-3, 1.0
0.0, 0.0, 2.0
1.0, 3.0E-3, 2.0
2.0, 6.0E-3, 2.0
3.0, 9.0E-3, 2.0
4.0, 12.0E-3, 2.0
5.0, 15.0E-3, 2.0
```

then we will get:

![](https://i.imgur.com/U6gWUhk.png)
