# Result Handling Basics
This page is here to show you how to create and utilise `ResultTable` objects to store, display and output your numerical results.

## Creating a List
To handle results, `JISA` provides an interface called `ResultTable`.

Currently there are two implementations of `ResultTable`: `ResultList` and `ResultStream`. They both work in exactly the same way useage-wise, but underneath they handle the data differently:

* `ResultList` holds the results in memory.
* `ResultStream` streams any data you add to it directly to a file, saving memory but is slower.

As an example, let's say that we will be recording values of Frequency, Voltage and Current. Therefore we would write:
```Java
ResultTable results = new ResultList("Frequency", "Voltage", "Current");
```
Alternatively, to write the data directly to file with a `ResultStream`:
```java
ResultTable results = new ResultStream("fileName.csv", "Frequency", "Voltage", "Current");
```
We now have our newly created (and empty) list `results`. If we want, we can tell it what the units of each column are like so:
```Java
results.setUnits("Hz", "V", "A");
```
Now our `ResultTable` object is fully set-up. It is important to remember the structure we have just defined here:

|Column Number|Column Name|Column Units|
|-------------|-----------|------------|
|0            |Frequency  |Hz          |
|1            |Voltage    |V           |
|2            |Current    |A           |

## Adding Data
Every time we want to add a new row of data to the list we simply call `addData(...)` specifying the value for each column in order:
```Java
results.addData(frequencyValue, voltageValue, currentValue);
```
## Accessing Data
You can access data that has been added by looping over the object to access each individual row as `Result` objects like so
```Java
for (Result row : results) {
  // Do something with row
}
```
Effectively what that loop is saying is "for each `Result` object, which we shall call `row`, in `results` do this...".
You can then access the value of each column using `get(...)` like so:
```Java
for (Result row : results) {
  double frequency = row.get(0);
  double voltage   = row.get(1);
  double current   = row.get(2);
}
```
## Outputting Data On-Screen
If you want to quickly output the data to the terminal in a formatted way you can use the `outputTable()` method like so:
```Java
results.outputTable();
```
The result of this is something like:
```
+================+=============+=============+
| Frequency [Hz] | Voltage [V] | Current [A] |
+================+=============+=============+
| 10.349406      | 94.707796   | 63.744994   |
+----------------+-------------+-------------+
| 18.797057      | 28.751628   | 67.978854   |
+----------------+-------------+-------------+
| 74.616748      | 43.110006   | 85.083894   |
+----------------+-------------+-------------+
| 88.922485      | 99.243432   | 39.898918   |
+----------------+-------------+-------------+
| 34.406988      | 68.730141   | 74.490655   |
+----------------+-------------+-------------+
| 75.026280      | 68.439773   | 44.192605   |
+----------------+-------------+-------------+
| 2.192090       | 45.453497   | 34.654012   |
+----------------+-------------+-------------+
| 34.165983      | 49.816690   | 26.125189   |
+----------------+-------------+-------------+
| 1.687344       | 33.906323   | 70.941910   |
+----------------+-------------+-------------+
| 99.853003      | 18.465160   | 43.613755   |
+----------------+-------------+-------------+
```
## Writing Data to File
To write the data as a CSV file, simply use the `output(...)` method like so:
```Java
results.output("file-name.csv");
```
Of course, if you're using a `ResultStream` this will be done automatically as you add data. However, you can still call `output(...)` to output again elsewhere if you so wish.

Alternatively, you can output the data as a MATLAB script to load the columns in as variables in MATLAB using the `outputMATLAB(...)` method. With this method you need to specify the variable name for each column:
```Java
results.outputMATLAB("file-name.m", "F", "V", "I");
```
The above example will create a MATLAB script that will load-in the data, putting the Frequency column in the MATLAB variable `F`, Voltage into `V` and Current into `I`.