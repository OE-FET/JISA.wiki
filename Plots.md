<p align="center"><img src="https://i.imgur.com/TMV0Qh7.png"/></p>

# Plots

It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

### Contents

1.  [Creating a Plot](#creating-a-plot)
2.  [Creating a Series](#creating-a-series)
3.  [Live-Plotting Results](#live-plotting-results)
    -   [Individual Columns](#auto-plot-individual-columns)
    -   [All Columns](#auto-plot-all-columns)
    -   [Split Series](#split-series)
    -   [Filtering](#filtering)
    -   [Functions of Columns](#plotting-functions-of-columns)
4.  [Styling Series](#styling-series)
    -   [Changing Colours](#changing-colours)
    -   [Customising the Markers](#customising-the-markers)
    -   [Customising the Line](#customising-the-line)
    -   [Chaining Methods](#chaining-methods)
5.  [Auto-Fitting Series](#auto-fitting-series)
6.  [Working with Large Data-Sets](#working-with-large-data-sets)
7.  [Controlling Plots](#controlling-plots)
    -   [Axis Limits](#axis-limits)
    -   [Axis Scaling (Linear or Log)](#axis-scaling)
    -   [Point Ordering](#point-ordering)
8.  [Scale Slider](#scale-slider)
9.  [Plot Toolbar](#plot-toolbar)
10. [Saving Plots](#saving-plots)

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

## Creating a Series

<p align="right"><a href="#contents">Top ↑</a></p>

To add data to the plot, we first need to create a series. To do this use the `createSeries()` method like so:

**Java**

```java
Series mySeries = myPlot.createSeries()
```

**Kotlin**

```kotlin
var mySeries = myPlot.createSeries()
```

**Python**

```python
mySeries = myPlot.createSeries()
```

You can specify extra options by chaining methods like so:

```java
mySeries.setName("Name")
        .setColour(Colour.TEAL)
        .setLineWidth(2.5)
        .showMarkers(true);
```

In the above example, we have set the name of the series to "My Data", set it to appear teal in colour, set its line width to 2.5 pixels and told it to show markers for each data point.

Since these are chainable, you can call them all in one go when creating the series like so:

```java
Series mySeries = myPlot.createSeries()
                        .setName("Name")
                        .setColour(Colour.TEAL)
                        .setLineWidth(2.5)
                        .showMarkers(true);
```

Now, to add data to the series, use the `addPoint(...)` method like so:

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
    mySeries.addPoint(x, sin(x))
```

**Kotlin**

```kotlin
val values = Util.makeLinearArray(0.0, 2.0*Math.PI, 100)

for (x in values) {
    mySeries.addPoint(x, sin(x))
}
```

![](https://i.imgur.com/68XtLIu.png)

## Live-Plotting Results

<p align="right"><a href="#contents">Top ↑</a></p>

You can create data series that automatically track the contents of a `ResultTable` when using a `Plot`. There are several means of doing this, depending on what you are wanting to achieve. In general, this lets you:

-   Plot individual columns of a `ResultTable` against one-another
-   Plot all columns of a `ResultTable` against one of them
-   Automatically split into separate series based on a column
-   Filter rows to plot based on a condition
-   Plot functions of column values

### Auto-Plot Individual Columns

<p align="right"><a href="#contents">Top ↑</a></p>

The first thing to learn is the `watch(...)` method. Calling this on a `Series` will tell it to watch a given `ResultTable` object and live plot two of its columns as it's updated.

If no columns are specified, the first two are automatically chosen (ie column 0 on the x-axis, column 1 on the y-axis).

**Java**

```java
Plot plot = new Plot("Plot Title");

ResultTable results = new ResultList(
  new Col("Voltage", "V"),
  new Col("Current", "A"),
  new Col("Gate", "V")
);

Series series  = plot.createSeries()
                     .watch(results);
```

**Kotlin**

```kotlin
val plot = Plot("Plot Title")

val results = ResultList(
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Gate", "V")
)

val series = plot.createSeries()
                 .watch(results)
```

**Python**

```python
plot = Plot("Plot Title")

results = ResultList([
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Gate", "V")
])

series = (plot.createSeries()
              .watch(results))
```

![](https://i.imgur.com/J2WtCWQ.png)

To manually specify the columns to plot, add them afterwards like so:

```java
plot.createSeries()
    .watch(results, 0, 1); // Plot 0 on x, 1 on y.
```

Using this, you can plot different columns as different series like so:

```java
// Plot column 1 against 0 in teal
plot.createSeries()
    .watch(results, 0, 1)
    .setName("Drain Current")
    .setColour(Colour.TEAL);

// Plot column 2 against 0 in purple
plot.createSeries()
    .watch(results, 0, 2)
    .setName("Gate Voltage")
    .setColour(Colour.PURPLE);
```

This will result in both the `"Current"` and `"Gate"` columns being plotted against `"Voltage"` in teal and purple respectively.

You can also quickly make a plot to plot two columns all in one go like so:

**Java**

```java
// Creates a plot that live-plots column 1 vs column 0 in results
Plot plot = new Plot("Plot Title", results, 0, 1);
```

**Kotlin**

```kotlin
// Creates a plot that live-plots column 1 vs column 0 in results
val plot = Plot("Plot Title", results, 0, 1)
```

**Python**

```python
# Creates a plot that live-plots column 1 vs column 0 in results
plot = Plot("Plot Title", results, 0, 1)
```

### Auto-Plot All Columns

You can tell `JISA` to plot all columns in a `ResultTable` in separate series using `watchAll(...)`:

```java
plot.createSeries()
    .watchAll(results);
```

For example:

**Java**

```java
Plot        plot    = new Plot("Plot Title", "Time [s]", "Values");

ResultTable results = new ResultList(
  new Col("Time", "s"),
  new Col("Voltage", "V"),
  new Col("Current", "A"),
  new Col("Power", "W")
);

Series series = plot.createSeries()
                    .watchAll(results);
```

**Kotlin**

```kotlin
val plot    = Plot("Plot Title", "Time [s]", "Values")

val results = ResultList(
  Col("Time", "s"),
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Power", "W")
)

val series = plot.createSeries()
                 .watchAll(results)
```

**Python**

```python
plot    = Plot("Plot Title", "Time [s]", "Values")

results = ResultList([
  Col("Time", "s"),
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Power", "W")
])

series = (plot.createSeries()
              .watchAll(results))
```

will result in:

![](https://i.imgur.com/erIEiDW.png)


This will plot all but the first column against the first column. To specify a different column to plot against, specify its index like so:

```java
plot.createSeries()
    .watchAll(results, 3);
```

In the above example, we plot all columns except column 3, against column 3 on the x-axis.

You can do this all in one go like so:

**Java**

```java
Plot plot = new Plot("Plot Title", results);    // All against column 0
// == or ==
Plot plot = new Plot("Plot Title", results, 3); // All against column 3
```

**Kotlin**

```kotlin
val plot = Plot("Plot Title", results)    // All against column 0
// == or ==
val plot = Plot("Plot Title", results, 3) // All against column 3
```

**Python**

```python
plot = Plot("Plot Title", results)    # All against column 0
// == or ==
plot = Plot("Plot Title", results, 3) # All against column 3
```

### Split Series

<p align="right"><a href="#contents">Top ↑</a></p>

If you have data that you want to split into different series automatically by one of its columns you can call upon `split(...)` like so:

```java
plot.createSeries()
    .watchList(results)  // Plot column 1 vs 0 of this ResultTable
    .split(3);           // Split based on value in column 3
```

For example, returning to our example before with "Voltage", "Current" and "Gate" values, let's say that we want to split into series based on the value of `"Gate"`.

**Java**

```java
Plot plot = new Plot("Plot Title");

ResultTable results = new ResultList(
  new Col("Voltage", "V"),
  new Col("Current", "A"),
  new Col("Gate", "V")
);

SeriesGroup series = plot.createSeries()
                         .watch(results, 0, 1)  // Plot current vs voltage
                         .split(2);             // Split by gate
```

**Kotlin**

```kotlin
val plot = Plot("Plot Title")

val results = ResultList(
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Gate", "V")
)

val series = plot.createSeries()
                 .watch(results, 0, 1)  // Plot current vs voltage
                 .split(2)              // Split by gate
```

**Python**

```python
plot = Plot("Plot Title")

results = ResultList([
  Col("Voltage", "V"),
  Col("Current", "A"),
  Col("Gate", "V")
])

series = plot.createSeries().watch(results, 0, 1).split(2)
```

This results in:

![](https://i.imgur.com/R6gxY7d.png)

It is important to note that the `SeriesGroup` object returned by this method contains each data series automatically created to contain the split data. It has all the same methods as a regular `Series` but will instead perform the relevant action on all series that it holds (as well as applying those settings to any series that are created within it in the future).

You can also specify a custom format for the auto-generated series names like so:

```java
plot.createSeries()
    .watch(results, 0, 1)     // Plot current vs voltage
    .split(2, "Gate: %s V");  // Split by gate voltage    
```

This will produce the same result as above, but the legend will say "Gate: 2.0 V", "Gate: 3.0 V" etc instead of just the values.

### Filtering

<p align="right"><a href="#contents">Top ↑</a></p>

You can filter which rows from a `ResultTable` are plotted from a `watch(...)` call by invoking `filter(...)`. Before, we look at that, however, we need to recall how to specify a filtering condition. This is done by using a `Predicate` lambda. Simply put, this is a lambda expression that takes a row of data and returns either `true` or `false` depending whether it should pass the filter to not. For example, if we only wanted rows where column 2 is less than 5:

**Java**

```java
r -> r.get(2) < 5.0
```

**Kotlin**

```kotlin
{ r -> r.get(2) < 5.0 }
// == or ==
{ it.get(2) < 5.0 }
```

**Python**

```python
lambda r: r.get(2) < 5.0
```

When we have our filter condition figured out we just supply it to `filter(...)` like so:

**Java**

```java
plot.createSeries()
    .watch(results)
    .filter(r -> r.get(2) < 5.0);
```

**Kotlin**

```kotlin
plot.createSeries()
    .watch(results)
    .filter { it.get(2) < 5.0 }
```

**Python**

```python
(plot.createSeries()
     .watch(results)
     .filter(lambda r: r.get(2) < 5.0))
```

### Plotting Functions of Columns

<p align="right"><a href="#contents">Top ↑</a></p>

If you want to plot a function of the value in a column rather than just the raw data, you can swap out the integer column indices in `watch(...)` for `Evaluable` lambdas. For example, if we wanted to plot the absolute value of column 1 against column 0:

**Java**

```java
plot.createSeries()
    .watch(results, r -> r.get(0), r -> Math.abs(r.get(1)));
```

**Kotlin**

```kotlin
plot.createSeries()
    .watch(results, { it.get(0) }, { abs(it.get(1)) })
```

**Python**

```python
(plot.createSeries()
     .watch(results, lambda r: r.get(0), lambda r: abs(r.get(1))))
```

You can also specify an `Evaluable` for the `split(...)` column as well. For example, to split by the value of column 2, rounded down to the nearest integer:

```java
plot.createSeries()
    .watch(results)
    .split(r -> Math.floor(r.get(2)));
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

## Chaining Methods

As previously mentioned, these methods are all chainable meaning you can call them in one long chain. For instance, if we wanted to set the colour to black, marker shape to stars and name to "My Data Series":

```java
mySeries.setName("My Data Series")
        .setColour(Colour.BLACK)
        .setMarkerShape(Series.Shape.STAR);
```

Of course, this means that you can chain these from right after creating the series too:

```java
plot.createSeries()
    .setName("My Data Series")
    .setColour(Colour.BLACK)
    .setMarkerShape(Series.Shape.STAR);
```

## Auto-Fitting Series

You can get `JISA` to automatically fit polynomials to any data series by use of the `polyFit(...)` method. For example, let's say we have a `Series` called `series`.

Then by simply calling:

```java
series.polyFit(2);
```

`JISA` will automatically fit a 2nd-order polynomial to the data in `series` and plot the fit, automatically updating the fit every time a new data-point is added. This method will return a new `Series` object representing the now combined data series and fitted line, allowing you to control them simultaneously. Because of this, you can call `polyFit` immediately when creating a series just like all the styling and `ResultTable` methods covered previously:

**Java**

```java
ResultList  myResults = new ResultList("X", "Y");
Series      series    = plot.createSeries()
                            .watch(myResults) // Live-plot contents of myResults
                            .polyFit(3);      // Fit 3rd order polynomial curve
```

**Kotlin**

```kotlin
val myResults = ResultList("X", "Y")
val series    = plot.createSeries()
                    .watch(myResults) // Live-plot contents of myResults
                    .polyFit(3)       // Fit 3rd order polynomial curve
```

**Python**

```python
myResults = ResultList(["X", "Y"])
series    = (plot.createSeries()
                 .watch(myResults)   # Live-plot contents of myResults
                 .polyFit(3))        # Fit 3rd order polynomial curve
```

As an example, let's take a set of data that we wish to auto-split into series (see previous sections), then fit straight lines to.

**Java**

```java
Plot       plot   = new Plot("Title");
ResultList list   = new ResultList("X", "Y", "S");
Series     series = plot.createSeries()
                        .watch(list, 0, 1)
                        .split(2);

plot.show();

/* ... code to fill in list here ... */

series.polyFit(1);
```

**Kotlin**

```kotlin
val plot   = Plot("Title")
val list   = ResultList("X", "Y", "S")
val series = plot.createSeries()
                 .watch(list, 0, 1)
                 .split(2)

plot.show()

/* ... code to fill in list here ... */

series.polyFit(1)
```

**Python**

```python
plot   = Plot("Title")
list   = ResultList("X", "Y", "S")
series = (plot.createSeries()
              .watch(list, 0, 1)
              .split(2))

plot.show()

# ... code to fill in list here ...

series.polyFit(1)
```

![](https://i.imgur.com/TtSDTfd.png)

## Working with Large Data-Sets

<p align="right"><a href="#contents">Top ↑</a></p>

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

## Scale Slider

<p align="right"><a href="#contents">Top ↑</a></p>

You can optionally enable a slider at the bottom of the plot to allow the user to select which range of values to show on the x-axis like so:

```java
myPlot.showSlider(true);  // Show slider
myPlot.showSlider(false); // Hide slider
```

The slider will reduce the range of the x-axis to a percentage of the whole range, always ending with the right-most point. This feature is particularly useful for displaying long-term logs allowing the user to focus in on more recent events or an entire history at will.

The result looks like this:

![](https://i.imgur.com/RSbBCz0.png)

When sliding the slider to the left, the x-axis range reduces like so:

![](https://i.imgur.com/K9nBlXw.png)

## Plot Toolbar

<p align="right"><a href="#contents">Top ↑</a></p>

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
