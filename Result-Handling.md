![](https://i.imgur.com/OKNq5i9.png)

# Handling Results with `ResultTable`
For storing and subsequently dealing with experimental data, `JISA` offers the `ResultTable` structure. These act as tables, with a set number of columns which you can add rows of data to. You can then easily output this data to a file (ie in CSV format).

`ResultTable` is actually an abstract class. There are currently two implementations of it:
* `ResultList` - Holds data in memory
* `ResultStream` - Writes data directly to a CSV file without holding in memory

Since they both implement `ResultTable`, the way you interact with them is identical, the only difference is when you create them.

### Contents
1. [Creating a `ResultTable`](#creating-a-resulttable)
2. [Adding Data](#adding-data)
3. [Accessing Data](#accessing-data)
4. [Outputting Data](#outputting-data)
5. [Automatic Columns](#automatic-columns)

## Creating a `ResultTable`
<p align="right"><a href="#contents">Top ↑</a></p>

You can create a `ResultList` or `ResultStream` like so:

**Java**
```java
ResultTable list   = new ResultList("Col 1", "Col 2", ...);
ResultTable stream = new ResultStream("fileName.csv", "Col 1", "Col 2", ...);
```
**Kotlin**
```kotlin
var list   = ResultList("Col 1", "Col 2", ...)
var stream = ResultStream("fileName.csv", "Col 1", "Col 2", ...)
```
**Python**
```python
rlist  = ResultList(["Col 1", "Col 2", ...])
stream = ResultStream("fileName.csv", ["Col 1", "Col 2", ...])
```
(the `...` indicates that you can keep going adding more columns).

As you can see, the only real difference is that for a `ResultStream` you need to specify the file to stream the data to. You can then specify units for each column by use of the `setUnits(...)` method. For example, if we have the following:
```java
ResultTable results = new ResultList("Voltage", "Current", "Frequency");
```
then we might call:
```java
results.setUnits("V", "A", "Hz");
```
It helps to visualise the structure we have just defined here:

|Col No.|Col Name|Col Units|
|-------|--------|---------|
|0|Voltage|V|
|1|Current|A|
|2|Frequency|Hz|

Alternatively you can define column names and units all in one go by use of `Col` object like so:

**Java**
```java
ResultTable rList = new ResultList(
    new Col("Voltage", "V"),
    new Col("Current", "A"),
    new Col("Frequency", "Hz")
);

ResultTable rStream = new ResultStream(
    "fileName.csv",
    new Col("Voltage", "V"),
    new Col("Current", "A"),
    new Col("Frequency", "Hz")
);
```
**Kotlin**
```kotlin
var rList = ResultList(
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Frequency", "Hz")
)

var rStream = ResultStream(
    "fileName.csv",
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Frequency", "Hz")
)
```
**Python**
```python
rList = ResultList([
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Frequency", "Hz")
])

rStream = ResultStream(
    "fileName.csv", [
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Frequency", "Hz")
])
```

## Adding Data
<p align="right"><a href="#contents">Top ↑</a></p>

After creating a `ResultTable`, you can add data to it one row at a time by use of the `addData(...)` method. Taking our example from the previous section:
```java
ResultTable results = new ResultList("Voltage", "Current", "Frequency");
results.setUnits("V", "A", "Hz");
```
Each time we got a reading a voltage, current and frequency from whatever experiment we are running, ie:
```java
double voltage   = ...; // Get voltage from something
double current   = ...; // Get current from something
double frequency = ...; // Get frequency from something
```
then we can write:
```java
results.addData(voltage, current, frequency);
```

For example, if we were sweeping voltage on an SMU:

**Java**
```java
SMU         smu     = new K2450(new GPIBAddress(0, 12));
ResultTable results = new ResultList("Voltage", "Current");
results.setUnits("V", "A");

double[] voltages = Util.makeLinearArray(0, 60, 61);

smu.turnOn();
for (double v : voltages) {

    smu.setVoltage(v);
    Util.sleep(500);

    double voltage = smu.getVoltage();
    double current = smu.getCurrent();
    
    results.addData(voltage, current);

}
smu.turnOff();
```
**Kotlin**
```kotlin
var smu     = K2450(GPIBAddress(0, 12))
var results = ResultList("Voltage", "Current")
results.setUnits("V", "A")

var voltages = Util.makeLinearArray(0.0, 60.0, 61)

smu.turnOn()
for (v in voltages) {

    smu.setVoltage(v)
    Util.sleep(500)

    var voltage = smu.getVoltage()
    var current = smu.getCurrent()
    
    results.addData(voltage, current)    

}
smu.turnOff()
```
**Python**
```python
smu     = K2450(GPIBAddress(0, 12))
results = ResultList(["Voltage", "Current])
results.setUnits(["V", "A"])

voltages = Util.makeLinearArray(0.0, 60.0, 61)

smu.turnOn()
for v in voltages:
    
    smu.setVoltage(v)
    Util.sleep(500)
    
    voltage = smu.getVoltage()
    current = smu.getCurrent()
    
    results.addData([voltage, current])


smu.turnOff()
```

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
var results = ResultList("Voltage", "Current", "Temperature")

for (row in results) {
    var voltage     = row.get(0)
    var current     = row.get(1)
    var temperature = row.get(2)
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

## Outputting Data
<p align="right"><a href="#contents">Top ↑</a></p>

The main advantage to using a `ResultTable` object to store you data, as opposed to just a plain-old array, is that it provides convenient methods of outputting your data both to the terminal and to file. For instance, you can display the data in an ASCII table by using the `outputTable()` method like so:
```java
results.outputTable();
```
This will result in something like the following being output to the terminal:
```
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
```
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
    Col("Power", "W", { r -> r.get(0) * r.get(1) }),
    Col("Resistance", "Ohms", { r -> r.get(0) / r.get(1) })
)
```
**Python**
```python
rTable = ResultList(
    Col("Voltage", "V"),
    Col("Current", "A"),
    Col("Power", "W", lambda r: r.get(0) * r.get(1)),
    Col("Resistance", "Ohms", lambda r: r.get(0) / r.get(1))
)
```