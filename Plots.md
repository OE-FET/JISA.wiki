<p align="center"><img src="https://i.imgur.com/D4f3KIN.png"/></p>

# Plots

It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

### Contents

1.  [Creating a Plot](#creating-a-plot)
2.  [Adding Data Manually](#adding-data-manually)
3.  [Live Plotting ResultTable Objects](#live-plotting-resulttable-objects)
    -   [Quick Plot](#quick-plot)
    -   [Plot with Custom Columns](#plot-with-custom-columns)
    -   [Multiple Series](#multiple-series)
    -   [Automatic Series](#automatic-series)
    -   [Filtered Series](#filtered-series)
    -   [Extra Parameters for  `plot.watchList(...)`](#extra-parameters-for-plotwatchlist)
    -   [Plotting Functions of Columns](#plotting-functions-of-columns)
4.  [Styling Series](#styling-series)
    -   [Changing Colours](#changing-colours)
    -   [Customising the Markers](#customising-the-markers)
    -   [Customising the Line](#customising-the-line)
5.  [Auto-Fitting Series](#auto-fitting-series)
6.  [Working with Large Data-Sets](#working-with-large-data-sets)
7.  [Controlling Plots](#controlling-plots)
    -   [Axis Limits](#axis-limits)
    -   [Axis Scaling (Linear or Log)](#axis-scaling)
    -   [Point Ordering](#point-ordering)
8.  [Allowing User-Interaction](#allowing-user-interaction)
9.  [Saving Plots](#saving-plots)
10. [Plot Methods Reference](#plot-reference)
11. [Series Methods Reference](#series-reference)

## Creating a Plot

<p align="right"><a href="#contents">Top ↑</a></p>

The first this to do is to create a `Plot` object. This is easily done like so:

**Java**

```java
Plot myPlot = new Plot("Title", "X Label", "Y Label");
```

**Python**

```python
myPlot = Plot("Title", "X Label", "Y Label")
```

**Kotlin**

```kotlin
var myPlot = Plot("Title", "X Label", "Y Label")
```

This will create a plot with the specified title and axis labels. If we now show it like so:

```java
myPlot.show();
```

we will see the following window appear:
![](https://i.imgur.com/ZO90XQy.png)

## Adding Data Manually

<p align="right"><a href="#contents">Top ↑</a></p>

We can now start adding data. To do this, we need to first create a series to add data to like so:

**Java**

```java
// Specify name and colour
Series mySeries = myPlot.createSeries("Name", Colour.TEAL);

// Let JISA decide the colour
Series mySeries = myPlot.createSeries("Name");

// Let JISA decide the name and colour
Series mySeries = myPlot.createSeries();
```

**Kotlin**

```kotlin
// Specify name and colour
var mySeries = myPlot.createSeries("Name", Colour.TEAL)

// Let JISA decide the colour
var mySeries = myPlot.createSeries("Name")

// Let JISA decide the name and colour
var mySeries = myPlot.createSeries()
```

**Python**

```python
# Specify name and colour
mySeries = myPlot.createSeries("Name", Colour.TEAL);

# Let JISA decide the colour
mySeries = myPlot.createSeries("Name");

# Let JISA decide the name and colour
mySeries = myPlot.createSeries();
```

In the above example, we have created a series called "Name" that will appear as teal in colour. Now that we've done that, we can add data points to the series like so:

```java
mySeries.addPoint(0, 10);
mySeries.addPoint(1, 42);
mySeries.addPoint(2, 12);
mySeries.addPoint(3, 33);
mySeries.addPoint(4, 95);
mySeries.addPoint(5, 25);
```

The result looks like:

![](https://i.imgur.com/k3sPPUJ.png)

Alternatively:

**Java**

```java
double[] values = Util.makeLinearArray(0, 2.0*Math.PI, 100);

for (double x : values) {
    mySeries.addPoint(x, Math.sin(x));
}
```

**Python**

```python
values = Util.makeLinearArray(0.0, 2.0*Math.PI, 100)

for x in values:
    mySeries.addPoint(x, Math.sin(x))
```

**Kotlin**

```kotlin
var values = Util.makeLinearArray(0.0, 2.0*Math.PI, 100)

for (x in values) {
    mySeries.addPoint(x, Math.sin(x))
}
```

![](https://i.imgur.com/68XtLIu.png)

## Live Plotting ResultTable Objects

<p align="right"><a href="#contents">Top ↑</a></p>

You can create data series that automatically track the contents of a `ResultTable` when using a `Plot`. There are several means of doing this, depending on what you are wanting to achieve. In general, this lets you:

-   Plot one columns of a `ResultTable` against another
-   Automatically split into separate series based on a column
-   Filter rows to plot based on a condition
-   Plot functions of column values

### Quick Plot

<p align="right"><a href="#contents">Top ↑</a></p>

In the simplest case of wanting to plot a `ResultTable` with 2 columns (ie column 0 on x and column 1 on y), then we can quickly achieve this by writing:

```java
Plot plot = new Plot("Plot Title", rTable);
```

If `rTable` was the following:

```java
ResultTable rTable = new ResultList("Voltage", "Current");
rTable.setUnits("V", "A");
```

then this will result in the x-axis being `"Voltage [V]"` and the y-axis being `"Current [A]"`, like so (after data is added to `rTable`):

![](https://i.imgur.com/J2WtCWQ.png)

This can also be achieved after a `Plot` has been instantiated the normal way by use of `watchList(...)`:

```java
Plot   plot       = new Plot("Plot Title", "Voltage [V]", "Current [A]");
Series dataSeries = plot.watchList(rTable);
```

This way you will get a `Series` object that represents the data series which can be used to style, configure and manage the series as shown in later sections.

**Kotlin**

```kotlin
// Using constructor
var quickPlot  = Plot("Plot Title", rTable)
// Using watchList(...)
var plot       = Plot("Plot Title", "Voltage [V]", "Current [A]")
var dataSeries = plot.watchList(rTable)
```

**Python**

```python
quickPlot  = Plot("Plot Title", rTable)

plot       = Plot("Plot Title", "Voltage [V]", "Current [A]")
dataSeries = plot.watchList(rTable)
```

### Plot with Custom Columns

<p align="right"><a href="#contents">Top ↑</a></p>

In this example we shall use the following `ResultTable`:

```java
ResultTable rTable = new ResultList("Voltage", "Current", "Power", "Time");
rTable.setUnits("V", "A", "W", "s");
```

If you want to plot something other than the first two columns, you can simply  specify their indices like so:

```java
Plot plot = new Plot("Plot Title", rTable, 3, 2);
```

In this example we would be plotting column 3 on the x-axis and column 2 on the y-axis, ie `"Time [s]"` on x and `"Power [W]"` on y, like so:

![](https://i.imgur.com/vzGTbEe.png)

The same, but using `watchList(...)`:

```java
Plot   plot       = new Plot("Plot Title", "Time [s]", "Power [W]");
Series dataSeries = plot.watchList(rTable, 3, 2);
```

**Kotlin**

```kotlin
// Using constructor
var quickPlot  = Plot("Plot Title", rTable, 3, 2)
// Using watchList(...)
var plot       = Plot("Plot Title", "Time [s]", "Power [W]")
var dataSeries = plot.watchList(rTable, 3, 2)
```

**Python**

```python
quickPlot  = Plot("Plot Title", rTable, 3, 2)

plot       = Plot("Plot Title", "Time [s]", "Power [W]")
dataSeries = plot.watchList(rTable, 3, 2)
```

### Multiple Series

<p align="right"><a href="#contents">Top ↑</a></p>

To plot one column on the x-axis and all others on y use the `watchAll(...)` method like so:

**Java**

```java
// For plotting all against the first column
Series group = plot.watchAll(rTable);

// To specify which column is on x instead write
Series group = plot.watchAll(rTable, 3);
```

**Kotlin**

```kotlin
// For plotting all against the first column
var group = plot.watchAll(rTable)

// To specify which column is on x instead write
var group = plot.watchAll(rTable, 3)
```

**Python**

```python
// For plotting all against the first column
group = plot.watchAll(rTable)

// To specify which column is on x instead write
group = plot.watchAll(rTable, 3)
```

To plot only specific columns, create multiple series individually using `watchList(...)`:

**Java**

```java
Plot plot = new Plot("Plot Title", "Time [s]", "Values");

Series voltage = plot.watchList(rTable, 3, 0); // 0 (V) vs 3 (t)
Series current = plot.watchList(rTable, 3, 1); // 1 (I) vs 3 (t)
Series power   = plot.watchList(rTable, 3, 2); // 2 (P) vs 3 (t)
```

![](https://i.imgur.com/erIEiDW.png)

**Kotlin**

```kotlin
var plot = Plot("Plot Title", "Time [s]", "Values")

var voltage = plot.watchList(rTable, 3, 0)
var current = plot.watchList(rTable, 3, 1)
var power   = plot.watchList(rTable, 3, 2)
```

**Python**

```python
plot = Plot("Plot Title", "Time [s]", "Values")

voltage = plot.watchList(rTable, 3, 0)
current = plot.watchList(rTable, 3, 1)
power   = plot.watchList(rTable, 3, 2)
```

### Automatic series

<p align="right"><a href="#contents">Top ↑</a></p>

If you have data that you want to split into different series automatically by one of its columns you can simply specify the column to split by like so:

```java
Plot plot = new Plot("Plot Title", rTable, xColumn, yColumn, sColumn);
```

For example if we have the following:

```java
ResultTable rTable = new ResultList("Voltage", "Current", "Gate Voltage");
rTable.setUnits("V", "A", "V");
```

then it is likely that we will want to plot current vs voltage, split by gate voltage. To do this we would write:

```java
Plot plot = new Plot("Plot Title", rTable, 0, 1, 2);
```

or, to do it manually, you need to use `watchListSplit(...)`:

```java
Plot        plot       = new Plot("Plot Title", "Voltage [V]", "Current [A]");
SeriesGroup autoSeries = plot.watchListSplit(rTable, 0, 1, 2);
```

This results in:
![](https://i.imgur.com/D4f3KIN.png)

It is important to note that the `SeriesGroup` object returned by this method contains each data series automatically created to contain the split data. It has all the same methods as a regular `Series` but will instead perform the relevant action on all series that it holds (as well as applying those settings to any series that are created within it in the future).

**Kotlin**

```kotlin
var quickPlot  = Plot("Plot Title", rTable, 0, 1, 2)

var plot       = Plot("Plot Title", "Voltage [V]", "Current [A]")
var autoSeries = plot.watchListSplit(rTable, 0, 1, 2)
```

**Python**

```python
quickPlot  = Plot("Plot Title", rTable, 0, 1, 2)

plot       = Plot("Plot Title", "Voltage [V]", "Current [A]")
autoSeries = plot.watchListSplit(rTable, 0, 1, 2)
```

### Filtered Series

<p align="right"><a href="#contents">Top ↑</a></p>

You can filter which rows from a `ResultTable` are plotted in any series created by `watchList(...)` by specifying a `Predicate`. As a reminder: a `Predicate` is essentially a test that will return `true` or `false` (specified using a lambda expression). In this case we want to specify a test that will return `true` for rows that we want and `false` for those that we don't.

Let's say we have the following `ResultTable`:

```java
ResultTable rTable = new ResultList("Time", "Voltage", "Current");
rTable.setUnits("s", "V", "A");
```

Now, let's say we want to plot current vs voltage, but only values recorded at a time greater than 5 seconds. In this case our predicate will look like:

```java
(r) -> r.get(0) > 5.0
```

In this lambda expression `r` is the individual row of the `ResultTable` that is being looked at (ie a `Result` object). We are then specifying that column 0 must be greater than 5.0 in value. Using this, we write:

```java
Series dataSeries = plot.watchList(rTable, 1, 2, (r) -> r.get(0) > 5.0);
```

Likewise, this can be done with automatically generated series too:

```java
SeriesGroup group = plot.watchListSplit(rTable, 0, 1, 2, (r) -> r.get(3) == 50.0);
```

In this example, we have created a series group that will plot column 0 on x, 1 on y, split by 2, plotting only points where column 3 is equal to 50.0.

**Kotlin**

```kotlin
var dataSeries = plot.watchList(rTable, 1, 2, { r -> r.get(0) > 5.0 })
var group      = plot.watchListSplit(rTable, 0, 1, 2, { r -> r.get(3) == 50.0 })
```

**Python**

```python
dataSeries = plot.watchList(rTable, 1, 2, lambda r: r.get(0) > 5.0)
group      = plot.watchListSplit(rTable, 0, 1, 2, lambda r: r.get(3) == 50.0)
```

### Extra Parameters for `plot.watchList(...)`

<p align="right"><a href="#contents">Top ↑</a></p>

You can specify the name and colour of a series when creating it like so:

```java
Series series1 = plot.watchList(rTable, 0, 1, "Name", Colour.PURPLE);
Series series2 = plot.watchList(rTable, 0, 1, (r) -> r.get(2) > 5.0, "Name", Colour.PURPLE);
```

Both the name and the colour can be changed later if desired. If you do not specify these, `JISA` will decide what they should be automatically. For names this is generally the title of the column plotted on the y-axis.

For `watchListSplit(...)` you can specify the pattern to use for series names:

```java
SeriesGroup split = plot.watchListSplit(rTable, 0, 1, 2, "Gate = %.02f V");
```

### Plotting Functions of Columns

<p align="right"><a href="#contents">Top ↑</a></p>

Often you will want to plot not just the raw value in a column, but some function of it or even multiple columns. To do this, you can specify lambda expressions instead of column numbers. This can be done for the x column, y column and even the split column. However, specifying this for one means you must do it this way for all of them.

For example, if we have the following `ResultTable`:

```java
ResultTable rTable = new ResultList("Voltage", "Current", "Gate");
```

and we wanted to plot the absolute value of current on y and voltage on x, then we would write:

**Java**

```java
Series series = plot.watchList(
    rTable,
    (r) -> r.get(0),
    (r) -> Math.abs(r.get(1))
);
```

**Kotlin**

```kotlin
var series = plot.watchList(
    rTable,
    { r -> r.get(0) },
    { r -> Math.abs(r.get(1)) }
)
```

**Python**

```python
series = plot.watchList(
    rTable,
    lambda r: r.get(0),
    lambda r: abs(r.get(1))
)
```

For an auto-splitting series-group:

**Java**

```java
SeriesGroup series = plot.watchListSplit(
    rTable,
    (r) -> r.get(0),             // x-axis
    (r) -> Math.abs(r.get(1)),   // y-axis
    (r) -> r.get(2)              // Split
);
```

**Kotlin**

```kotlin
var series = plot.watchListSplit(
    rTable,
    { r -> r.get(0) },
    { r -> Math.abs(r.get(1)) },
    { r -> r.get(2) }
)
```

**Python**

```python
series = plot.watchListSplit(
    rTable,
    lambda r: r.get(0),
    lambda r: abs(r.get(1)),
    lambda r: r.get(2)
)
```

## Styling Series

<p align="right"><a href="#contents">Top ↑</a></p>

Now that we have a data series, in the form of a `Series` object, we can customise how it looks somewhat. Specifically we can:

-   Change its colour
-   Show/hide its markers
-   Change its marker shape
-   Change the line width
-   Hide the line entirely

### Changing Colours

<p align="right"><a href="#contents">Top ↑</a></p>

To change the colour of a series, use `setColour(...)` like so:

```java
mySeries.setColour(Colour.PURPLE);
```

![](https://i.imgur.com/kj9pu7g.png)

### Customising the Markers

<p align="right"><a href="#contents">Top ↑</a></p>

We can hide the data point markers like so:

```java
mySeries.showMarkers(false);
```

![](https://i.imgur.com/rhggJ0k.png)

You can also change the symbols like so:

```java
mySeries.setMarkerShape(shape, size);
// == or ==
mySeries.setMarkerShape(shape);
```

The available shapes are:

```java
Series.Shape.CIRCLE;
Series.Shape.DOT;
Series.Shape.SQUARE;
Series.Shape.DIAMOND;
Series.Shape.CROSS;
Series.Shape.TRIANGLE;
Series.Shape.STAR;
```

For example:

```java
mySeries.setMarkerShape(Series.Shape.STAR, 8.0);
```

![](https://i.imgur.com/UthyUUb.png)

### Customising the Line

<p align="right"><a href="#contents">Top ↑</a></p>

You can alter the line width using:

```java
mySeries.setLineWidth(15.0);
```

![](https://i.imgur.com/9UF0YRX.png)

You can set the width to 0 to hide the line:

```java
mySeries.setLineWidth(0.0);
```

![](https://i.imgur.com/0dH0fhh.png)

## Auto-Fitting Series

You can get `JISA` to automatically fit polynomials to any data series by use of the `polyFit(...)` method. For example, let's say we have a `Series` called `series`.

Then by simply calling:
```java
series.polyFit(2);
```

`JISA` will automatically fit a 2nd-order polynomial to the data in `series` and plot the fit, automatically updating the fit every time a new data-point is added. This method will return a new `Series` object representing the now combined data series and fitted line, allowing you to control them simultaneously. Because of this, you can call `polyFit` immediately when creating a series. For example:

**Java**

```java
ResultList  myResults = new ResultList("X", "Y");
Series      series    = plot.watchList(myResults).polyFit(3);
```

**Kotlin**

```kotlin
var myResults = ResultList("X", "Y")
var series    = plot.watchList(myResults).polyFit(3)
```

**Python**

```python
myResults = ResultList("X", "Y")
series    = plot.watchList(myResults).polyFit(3)
```

As an example, let's take a set of data that we wish to auto-split into series (see previous sections), then fit straight lines to.

**Java**

```java
Plot       plot   = new Plot("Title");
ResultList list   = new ResultList("X", "Y", "S");
Series     series = plot.watchListSplit(list, 0, 1, 2);

plot.show();

/* ... code to fill in list here ... */

series.polyFit(1);
```

**Kotlin**

```kotlin
val plot   = Plot("Title")
val list   = ResultList("X", "Y", "S")
val series = plot.watchListSplit(list, 0, 1, 2)

plot.show()

/* ... code to fill in list here ... */

series.polyFit(1)
```

**Python**

```python
plot   = Plot("Title")
list   = ResultList("X", "Y", "S")
series = plot.watchListSplit(list, 0, 1, 2)

plot.show()

# ... code to fill in list here ...

series.polyFit(1)
```

![](https://i.imgur.com/TtSDTfd.png)

## Working with Large Data-Sets

<p align="right"><a href="#contents">Top ↑</a></p>

When working with large amounts of data (ie thousands, tens of thousands, depending on your hardware), there are several problems you could walk into.
1\. The data itself taking up too much memory
2\. Plotted data points taking up too much memory
3\. Large number of plotted data points causing GUI to become unresponsive

To avoid this `JISA` provides several counter-measures. The first is to use the `ResultStream` implementation of `ResultTable` instead of `ResultList`. This will write your data directly to disk instead of holding it in memory thus allaying the first problem.

There are two methods that can be used to avoid the last two. They both involve limiting the number of points that are displayed on the plot, either by:
1\. Intelligently removing points when hitting a maximum value whilst preserving shape as best as possible
2\. Removing points out of a certain range of the latest

By default, the first is set to occur for series that automatically track `ResultTable` objects when reaching 1000 points. However, you can impose any limit you want (including none at all) by using:

```java
series.setAutoReduction(40, 80); // Reduce to 40 points when hitting 80
series.disableAutoReduction();   // No Limit
```

The result of no limit vs 40 point limit:

![](https://i.imgur.com/6UvXhgp.png)

The second can be enacted by invoking the `setXAutoRemove(...)` or `setYAutoRemove(...)` method like so:

```java
series.setXAutoRemove(52.6);
```

This will remove points that are more than 52.6 away from the greatest x value.

## Controlling Plots

<p align="right"><a href="#contents">Top ↑</a></p>

There are several ways of controlling the plot. These controls relate to things pertinent to the entire plot, not just a single series. These include:

-   Axis limits
-   Using logarithmic or linear scaling
-   How lines are drawn

### Axis Limits

<p align="right"><a href="#contents">Top ↑</a></p>

You can manually set the limits on each axis like so:

```java
myPlot.setXLimits(min, max);
myPlot.setYLimits(min, max);
```

or, to return them to auto:

```java
myPlot.autoXLimits();
myPlot.autoYLimits();
```

Alternatively, you can make them "track" the latest values like so:

```java
myPlot.setXAutoTrack(range);
myPlot.setYAutoTrack(range);
```

this will cause the limits to automatically adjust to view only points within the given range of the largest value point in that axis. For example, if you are displaying a temperature log and set the range to 1 hour, then the plot will focus on the last 1 hours worth of data.

### Axis Scaling

<p align="right"><a href="#contents">Top ↑</a></p>

You can change the scale either of the axes use (linear or logarithmic) by use of `setXAxisType(...)`/`setYAxisType(...)` like so:

```java
myPlot.setXAxisType(Plot.AxisType.LINEAR);      // Default
myPlot.setXAxisType(Plot.AxisType.LOGARITHMIC); // Log scale

myPlot.setYAxisType(Plot.AxisType.LINEAR);      // Default
myPlot.setYAxisType(Plot.AxisType.LOGARITHMIC); // Log scale
```

For example, plotting `y = exp(x)`:

![](https://i.imgur.com/quryVSE.png)

### Point Ordering

<p align="right"><a href="#contents">Top ↑</a></p>

By default, points added to data series will be ordered by their value on the x-axis. If we were to try and plot a circle like so:

```java
Series data = myPlot.createSeries("Circle");

for (double t : Util.makeLinearArray(0, 2*Math.PI, 25)) {
    data,addPoint(Math.cos(t), Math.sin(t));
}

myPlot.show();
```

the lines joining the points will be determined by their order on the x-axis, causing it to be drawn like so:

![](https://i.imgur.com/8f0Cm7N.png)

To change this so that the lines connect the dots in the order that they were added, we need to use the `setPointOrdering(...)` method like so:

```java
myPlot.setPointOrdering(Plot.Sort.ORDER_ADDED);
```

which will result in:

![](https://i.imgur.com/gYEAJ1R.png)

All available options are:

```java
myPlot.setPointOrdering(Plot.Sort.X_AXIS);      // by x-axis value (default)
myPlot.setPointOrdering(Plot.Sort.Y_AXIS);      // by y-axis value
myPlot.setPointOrdering(Plot.Sort.ORDER_ADDED); // by order added
```

## Allowing User-Interaction

<p align="right"><a href="#contents">Top ↑</a></p>

You can give the user some control over the plot by enabling the toolbar. This is done with the method:

```java
myPlot.showToolbar(true);  // Show toolbar
myPlot.showToolbar(false); // Hide toolbar
```

Enabling the toolbar will result in the following:

![](https://i.imgur.com/kfIotzS.png)

As we can see, the toolbar offers 3 modes for the user:
1\. Full: Automatically set the x and y limits to see the full plot

![](https://i.imgur.com/KVUZNKH.png)

2.  Drag: Allows the user to move the plot around by dragging the mouse

![](https://i.imgur.com/ozwg8ac.png)

3.  Zoom: Allows the user to zoom in on an area by drawing a box by dragging the mouse

![](https://i.imgur.com/lx3Yj5w.png)

You can also activate these modes in code by use of:

```java
myPlot.setAutoMode(); // Full
myPlot.setDragMode(); // Drag
myPlot.setZoomMode(); // Zoom
```

## Saving Plots

Plots can be saved as either png bitmap images, or svg vector graphics.

```java
// As PNG
myPlot.savePNG(fileName, width, height);

myPlot.saveSVG(fileName, width, height);
```

For example, if we had the following plot:

![](https://i.imgur.com/qhyyJUL.png)

and on it we called

```java
myPlot.saveSVG("plot.svg", 600.0, 500.0);
```

then this will save the plot as an SVG file called `plot.svg` with a size of 600x500 that looks like:

![](https://gist.githubusercontent.com/WuhrlWuhrd/6855c6841b010b9f75ba9e4e17747592/raw/3966dbe80167303e77fbee13f5c9438d485f69fc/hall.svg)

## Plot Reference

<p align="right"><a href="#contents">Top ↑</a></p>

_NB: Arguments shown in square brackets ([...]) are optional_

<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
Series series = plot.createSeries(
    String name,
    Color colour
);
</pre>
</td>
<td valign="middle">
Creates a new data series with the given name and colour, returning a <code>Series</code> object to represent and control it.
</td>
</tr>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
Series series = plot.watchList(
    ResultTable list,
    int xData,
    int yData,
    [Predicate&lt;Result&gt; filter,]
    String name,
    Color colour
);
</pre>
</td>
<td valign="middle">
Creates a new data series with the given name and colour that automatically tracks a <code>ResultTable</code>, plotting the specified x and y columns as it is updated. Optionally, the results plotted can be filtered by specifying a <code>Predicate</code>. By default the plot will start reducing the number of data points down to 1000 when hitting 2000 points.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
SeriesGroup group = plot.watchList(
    ResultTable list,
    int xData,
    int yData,
    int sData,
    [Predicate&lt;Result&gt; filter]
);
</pre>
</td>
<td valign="middle">
Creates a new group of data series that track a <code>ResultTable</code>. These series are automatically generated by splitting the data in the <code>ResultTable</code> by the value in the column specified by <code>sData</code>. This data can also be further filtered by specifying a <code>Predicate</code>.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.showToolbar(boolean show);
</pre>
</td>
<td valign="middle">
Sets whether the plot toolbar is shown to enable user-interaction, including the ability to auto-scale, drag and zoom.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setAutoMode();
</pre>
</td>
<td valign="middle">
Sets the plot into auto-mode, causing it to automatically adjust limits to fit in the entire displayed data-set. This is the same as pressing the "Full" button on the toolbar.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setDragMode();
</pre>
</td>
<td valign="middle">
Sets the plot into drag-mode. This mode lets the user move the plot around by dragging the mouse. This is the same as pressing the "Drag" button on the toolbar.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setZoomMode();
</pre>
</td>
<td valign="middle">
Sets the plot into zoom-mode. This mode lets the user zoom in to a region specified by drawing a rectangle with the mouse. This is the same as pressing the "Zoom" button on the toolbar.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.showLegend(boolean show);
</pre>
</td>
<td valign="middle">
Sets whether the legend is displayed or not.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setXLabel(String label);
</pre>
</td>
<td valign="middle">
Sets the label displayed on xthe x-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setYLabel(String label);
</pre>
</td>
<td valign="middle">
Sets the label displayed on the y-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
String label = plot.getXLabel();
</pre>
</td>
<td valign="middle">
Returns the label currently displayed on the x-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
String label = plot.getYLabel();
</pre>
</td>
<td valign="middle">
Returns the label currently displayed on the y-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setXLimits(
    double min,
    double max
);
</pre>
</td>
<td valign="middle">
Sets the limits of the x-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setYLimits(
    double min,
    double max
);
</pre>
</td>
<td valign="middle">
Sets the limits of the y-axis.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
Limits limits = plot.getXLimits();
</pre>
</td>
<td valign="middle">
Returns the limits of the x-axis as a <code>Limits</code> object.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
Limits limits = plot.getYLimits();
</pre>
</td>
<td valign="middle">
Returns the limits of the y-axis as a <code>Limits</code> object.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.autoXLimits();
</pre>
</td>
<td valign="middle">
Automatically sets the x-axis limits.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.autoYLimits();
</pre>
</td>
<td valign="middle">
Automatically sets the y-axis limits.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setXAutoTrack(double range);
</pre>
</td>
<td valign="middle">
Sets the x-axis to automatically adjust limits to only show data points with the specified range of the greatest x-value.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
plot.setYAutoTrack(double range);
</pre>
</td>
<td valign="middle">
Sets the y-axis to automatically adjust limits to only show data points with the specified range of the greatest x-value.
</td>
</tr>
</table>

## Series Reference

<p align="right"><a href="#contents">Top ↑</a></p>

_NB: Arguments shown in square brackets ([...]) are optional_

<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.addPoint(
    double x,
    double y
);
</pre>
</td>
<td valign="middle">
Adds a data-points to the series with the given x and y values.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
List points = series.getPoints();
</pre>
</td>
<td valign="middle">
Returns a list of the data-points in the series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.clear();
</pre>
</td>
<td valign="middle">
Removes all data-points from the series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.showMarkers(boolean show);
</pre>
</td>
<td valign="middle">
Sets whether markers indicating the positions of individual data-points should be shown.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setMarkerShape(
    Series.Shape shape,
    [double size]
);
</pre>
</td>
<td valign="middle">
Sets the shape and, optionally, size of markers used for plotting this series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setLineWidth(double width);
</pre>
</td>
<td valign="middle">
Sets the thickness of the line used by this series. Set to 0 to hide the line.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setColour(Color colour);
</pre>
</td>
<td valign="middle">
Sets the colour used to plot this series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
Color colour = series.getColour();
</pre>
</td>
<td valign="middle">
Returns the colour used to plot this series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setName(String name);
</pre>
</td>
<td valign="middle">
Sets the name of this series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
String name = series.getName();
</pre>
</td>
<td valign="middle">
Returns the name of this series.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setAutoReduction(
    int reduceTo,
    int limit
);
</pre>
</td>
<td valign="middle">
Sets the series to automatically reduce to <code>reduceTo</code> points when the number of points exceeds <code>limit</code>. If <code>limit</code> is set to <code>Integer.MAX_VALUE</code> then this reduction will only happen if triggered manually by <code>reduceNow()</code>.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.reduceNow();
</pre>
</td>
<td valign="middle">
Manually triggers the point-reduction to the size specified by <code>setAutoReduction(...)</code>.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.disableAutoReduction();
</pre>
</td>
<td valign="middle">
Disables any auto-reduction set by <code>setAutoReduction(...)</code>.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setXAutoRemove(double range);
</pre>
</td>
<td valign="middle">
Sets the series to automatically remove points that are <code>range</code> behind the leading x-value.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.setYAutoRemove(double range);
</pre>
</td>
<td valign="middle">
Sets the series to automatically remove points that are <code>range</code> behind the leading y-value.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.disableXAutoRemove();
</pre>
</td>
<td valign="middle">
Stops removing points automatically based on x-value.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.disableYAutoRemove();
</pre>
</td>
<td valign="middle">
Stops removing points automatically based on y-value.
</td>
</tr>
<tr>
<td valign="middle">
<pre lang="java">
series.restore();
</pre>
</td>
<td valign="middle">
Restores any removed/hidden points due to point-reduction or auto-removing.
</td>
</tr>
</table>
