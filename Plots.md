<p align="center"><img src="https://i.imgur.com/C2BAdPi.png"/></p>

# Plots
It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

### Contents
1. [Creating a Plot](#creating-a-plot)
2. [Adding Data Manually](#adding-data-manually)
3. [Adding Data from ResultTable Objects](#adding-data-from-resulttable-objects)
4. [Styling Series](#styling-series)
5. [Working with Large Data-Sets](#working-with-large-data-sets)
6. [Controlling Plots](#controlling-plots)
7. [Allowing User-Interaction](#allowing-user-interaction)
8. [Plot Methods Reference](#plot-reference)
9. [Series Methods Reference](#series-reference)

## Creating a Plot
<p align="right"><a href="#plots">Top ↑</a></p>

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
![](https://i.imgur.com/rG8uJjP.png)

## Adding Data Manually
<p align="right"><a href="#plots">Top ↑</a></p>

We can now start adding data. To do this, we need to first create a series to add data to like so:

**Java**
```java
Series mySeries = myPlot.createSeries("Name", Color.TEAL);
```
**Python**
```python
mySeries = myPlot.createSeries("Name", Color.TEAL)
```
**Kotlin**
```kotlin
var mySeries = myPlot.createSeries("Name", Color.TEAL)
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

## Adding Data from ResultTable Objects
<p align="right"><a href="#plots">Top ↑</a></p>

You can create data series that automatically track the contents of a `ResultTable` using the `watchList(...)` methods.

To simply plot one column against another:

**Java**
```java
Plot plot = new Plot("Data", "Time [s]", "Voltage [V] / Current [A]");

ResultTable list = new ResultList("Time", "Voltage", "Current");
list.setUnits("s", "V", "A");

Series voltSeries = plot.watchList(list, 0, 1, "Voltage", Color.BLUE);
Series currSeries = plot.watchList(list, 0, 2, "Current", Color.ORANGE);

plot.show();
```
**Python**
```python
plot = Plot("Data", "Time [s]", "Voltage [V] / Current [A]")

list = ResultList(["Time", "Voltage", "Current"])
list.setUnits(["s", "V", "A"])

voltSeries = plot.watchList(list, 0, 1, "Voltage", Color.BLUE)
currSeries = plot.watchList(list, 0, 2, "Current", Color.ORANGE)

plot.show()
```
**Kotlin**
```kotlin
var plot = Plot("Data", "Time [s]", "Voltage [V] / Current [A]")

var list = ResultList("Time", "Voltage", "Current")
list.setUnits("s", "V", "A")

var voltSeries = plot.watchList(list, 0, 1, "Voltage", Color.BLUE)
var currSeries = plot.watchList(list, 0, 2, "Current", Color.ORANGE)

plot.show()
```

In the above example, we have told it to plot column 0 (time) on the x-axis and column 1 (voltage) on the y-axis in the first series which we've called "Voltage" and set to appear as blue. Then we have told it to plot column 0 (time) on the x-axis and column 2 (current) on the y-axis for the second series which we've called "Current" and set to show as orange.

Now, as data is added to our `ResultTable` object, the plot will automatically update like so:

![](https://i.imgur.com/s2EWl7h.png)

If you have data that you want to split into different series automatically by one of its columns you can do that too using the following `watchList` method:
```java
SeriesGroup group = plot.watchList(list, xColumn, yColumn, sColumn);
```
In this case `sColumn` is the column number to use to automatically split the data. For example:

**Java**
```java
SeriesGroup group = plot.watchList(list, 0, 2, 1);
```
**Python**
```python
group = plot.watchList(list, 0, 2, 1)
```
**Kotlin**
```kotlin
var group = plot.watchList(list, 0, 2, 1)
```
This will plot Current against Time, split by Voltage, looking like:

![](https://i.imgur.com/C2BAdPi.png)

It is important to note that the `SeriesGroup` object returned by this method contains each data series automatically created to contain the split data. It has all the same methods as a regular `Series` but will instead perform the relevant action on all series that it holds (as well as applying those settings to any series that are created within it in the future).

You can define any of these `ResultTable` based series with a filter so that it only plots certain data-points:

**Java**
```java
Series series = plot.watchList(list, 0, 1, (r) -> r.get(2) < 5.0, "Name", Color.RED);
```
**Python**
```python
series = plot.watchList(list, 0, 1, lambda r : r.get(2) < 5.0, "Name", Color.RED)
```
**Kotlin**
```kotlin
series = plot.watchList(list, 0, 1, {r -> r.get(2) < 5.0}, "Name", Color.RED)
```
The above example will only include rows from the `ResultTable` where column 2 (current) is less than 5.0. To do the same, but with our auto-series splitting example:

**Java**
```java
SeriesGroup group = plot.watchList(list, 0, 2, 1, (r) -> r.get(2) < 5.0);
```
**Python**
```python
group = plot.watchList(list, 0, 2, 1, lambda r : r.get(2) < 5.0)
```
**Kotlin**
```kotlin
var group = plot.watchList(list, 0, 2, 1, {r -> r.get(2) < 5.0})
```
## Styling Series
<p align="right"><a href="#plots">Top ↑</a></p>

Now that we have a data series, in the form of a `Series` object, we can customise how it looks somewhat. For example, to change its colour use:
```java
mySeries.setColour(Color.PURPLE);
```

![](https://i.imgur.com/kj9pu7g.png)

We can also hide the data point markers like so:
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

You can alter the line width using:
```java
mySeries.setLineWidth(15.0);
```

![](https://i.imgur.com/9UF0YRX.png)

You can set the width to 0:
```java
mySeries.setLineWidth(0.0);
```

![](https://i.imgur.com/0dH0fhh.png)

## Working with Large Data-Sets
<p align="right"><a href="#plots">Top ↑</a></p>

When working with large amounts of data (ie thousands, tens of thousands, depending on your hardware), there are several problems you could walk into.
1. The data itself taking up too much memory
2. Plotted data points taking up too much memory
3. Large number of plotted data points causing GUI to become unresponsive

To avoid this `JISA` provides several counter-measures. The first is to use the `ResultStream` implementation of `ResultTable` instead of `ResultList`. This will write your data directly to disk instead of holding it in memory thus allaying the first problem.

There are two methods that can be used to avoid the last two. They both involve limiting the number of points that are displayed on the plot, either by:
1. Intelligently removing points when hitting a maximum value whilst preserving shape as best as possible
2. Removing points out of a certain range of the latest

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
<p align="right"><a href="#plots">Top ↑</a></p>

You can control the plot in multiple ways. For example, you can control the limits on each axis like so:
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

## Allowing User-Interaction
<p align="right"><a href="#plots">Top ↑</a></p>

You can give the user some control over the plot by enabling the toolbar. This is done with the method:
```java
myPlot.showToolbar(true);  // Show toolbar
myPlot.showToolbar(false); // Hide toolbar
```
Enabling the toolbar will result in the following:

![](https://i.imgur.com/kfIotzS.png)

As we can see, the toolbar offers 3 modes for the user:
1. Full: Automatically set the x and y limits to see the full plot

![](https://i.imgur.com/KVUZNKH.png)

2. Drag: Allows the user to move the plot around by dragging the mouse

![](https://i.imgur.com/ozwg8ac.png)

3. Zoom: Allows the user to zoom in on an area by drawing a box by dragging the mouse

![](https://i.imgur.com/lx3Yj5w.png)

You can also activate these modes in code by use of:
```java
myPlot.setAutoMode(); // Full
myPlot.setDragMode(); // Drag
myPlot.setZoomMode(); // Zoom
```
## Plot Reference
<p align="right"><a href="#plots">Top ↑</a></p>

*NB: Arguments shown in square brackets ([...]) are optional*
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
<p align="right"><a href="#plots">Top ↑</a></p>

*NB: Arguments shown in square brackets ([...]) are optional*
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