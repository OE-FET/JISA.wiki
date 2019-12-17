<p align="center"><img src="https://i.imgur.com/TMV0Qh7.png"/></p>

# Plots

It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

### Contents

1.  [Creating a Plot](#creating-a-plot)
2.  [Creating a Series](#creating-a-series)
3.  [Watching a ResultTable](#watching-a-resulttable)
    -   [Plotting Two Columns Against Each Other](#plotting-two-columns-against-each-other)
    -   [Two Columns with Error Bars](#two-columns-with-error-bars)
    -   [Auto-Splitting into Sub-Series](#auto-splitting-into-sub-series)
    -   [Plotting all Columns as Sub-Series](#plotting-all-columns-as-sub-series)
    -   [Filtering](#filtering)
    -   [Plotting Functions of Columns](#plotting-functions-of-columns)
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



## Quickly Plotting a ResultTable

When creating a `Plot` you can give it a `ResultTable` object and will automatically plot each column in it as a separate series against the first column.

For example, let's say we have the following:

```kotlin
val results = ResultList("Time", "Voltage", "Current", "Power")
```

Then if we were to create a `Plot` like so:

```kotlin
val plot = Plot("Plot Title", results);
```

we will end up with a plot of all but the first column plotted against the first column. In our case that means:

1. Voltage vs Time
2. Current vs Time
3. Power vs Time

When shown (`plot.show()`) we will see

<p align="center"><img src="https://i.imgur.com/AAuc1Lh.png"/></p>

If you want a different column on the x-axis, then specify its index. For instance if we wanted all columns against "Current":

```kotlin
val plot = Plot("Plot Title", results, 2)
```


## Manually Creating a Series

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

## Error Bars

<p align="right"><a href="#contents">Top ↑</a></p>

You can add y-axis error bars to your data points by specifying the +/- error value as a third argument when adding a point to a `Series`:

```java
series.addPoint(xValue, yValue, eValue);
```

For instance, if we take our previous example, then we can add a `+/- 0.2` error bar to each point like so:

```kotlin
for (x in values) {
    series.addPoint(x, sin(x), 0.2)
}
```

resulting in error bars like so

<p align="center"><img src="https://i.imgur.com/Vhdr1bY.png"/></p>

## Watching a ResultTable

<p align="right"><a href="#contents">Top ↑</a></p>

After creating a series:

```kotlin
val series = plot.createSeries()
```

you can make that series automatically track the contents of a `ResultTable` in a number of different ways. These are:

- Plot one column against another
- Plot one column against another using a third for error bar values
- Plot all columns as sub-series
- Split data into sub-series based on the value of a column
- Only plot certain points based on a filter
- Plot functions of columns (specified by lambdas)

### Plotting Two Columns Against Each Other

<p align="right"><a href="#contents">Top ↑</a></p>

The most basic example of making a `Series` watch a `ResultTable` is where it is set to plot one column against another. First, let's assume we have the following `Plot` and a `ResultTable` that has been filled with data:

```kotlin
val plot    = Plot("Plot Title")
val results = ResultList("Time", "Voltage", "Current", "Power")
```

and that we have now created a new series:

```kotlin
val series = plot.createSeries()
```

You can then instruct this series to follow two of the columns in your `ResultTable` by use of the `watch(...)` method:

```kotlin
series.watch(results, xCol, yCol)
```

where `xCol` and `yCol` are the indices of the x-axis and y-axis columns respectively. For instance, if we wanted to plot column 0 on the x-axis and column 3 on the y-axis:

```kotlin
series.watch(results, 0, 3)
```

This whole process can be condensed by chaining methods like so:

```kotlin
val series = plot.createSeries().watch(results, 0, 3)
```

if you omit the column indices like so:

```kotlin
plot.createSeries().watch(results)
```

then it will automatically choose columns `0` and `1`.

#### Java Example

```java
ResultList results = new ResultList("Time", "Voltage", "Current", "Power");
Plot       plot    = new Plot("Plot Title");
Series     series  = plot.createSeries().watch(results, 0, 3);

plot.show();
```

#### Kotlin Example

```kotlin
val results = ResultList("Time", "Voltage", "Current", "Power")
val plot    = Plot("Plot Title")
val series  = plot.createSeires().watch(results, 0, 3)

plot.show()
```

#### Python Example

```python
results = ResultList(["Time", "Voltage", "Current", "Power"])
plot    = Plot("Plot Title")
series  = plot.createSeries().watch(results, 0, 3)

plot.show()
```

All of these will result in:

<p align="center"><img src="https://i.imgur.com/BwRVOJt.png"/></p>

### Two Columns with Error Bars

<p align="right"><a href="#contents">Top ↑</a></p>

If we have a third column that we want to use for error values, then we can do so by specifying its index after those for the x-column and y-column like so:

```java
series.watch(results, xCol, yCol, eCol);
```

For instance, let's say we have the following:

```kotlin
val plot    = Plot("Plot Title")
val results = ResultList("Time", "Voltage", "Current", "Error")
```

then we could plot "Voltage" vs "Time" with error bars defined by "Error" like so:

```kotlin
plot.createSeries().watch(results, 0, 1, 3)
```

### Auto-Splitting into Sub-Series

<p align="right"><a href="#contents">Top ↑</a></p>

After creating a `Series` object that you have told to `watch(...)` two columns in a `ResultTable`, you can further instruct it to automatically split the data it plots into separate sub-series depending on the value of a third column.

This us done by use of `split(colNum)` where `colNum` is the column index of the column to split by. For example, let's say we have the following `ResultTable` and `Plot`:

```kotlin
val results = ResultList("Voltage", "Current", "Gate")
val plot    = Plot("Plot Title")
```

and we want to plot `Current` vs `Voltage` but grouped into series based on the value in `Gate`. If we've gone ahead and created a series that tracks Current vs Voltage like so:

```kotlin
val series = plot.createSeries().watch(results, 0 , 1)
```

then we can make it sort the data into sub-series based on column 2 ("Gate") by calling `split(...)` on it:

```kotlin
series.split(2)
```

Just as before, this can all be chained together like so:

```kotlin
val series = plot.createSeries().watch(results, 0, 1).split(2)
```

The result of this will look something like:

<p align="center"><img src="https://i.imgur.com/iCc9NdE.png"/></p>

You can further format the names generated for each sub-series by specifying a formatting pattern:

```kotlin
series.split(2, "Gate: %s V")
```

which will result in the following:

<p align="center"><img src="https://i.imgur.com/4mzZVMb.png"/></p>

### Plotting All Columns as Sub-Series

<p align="right"><a href="#contents">Top ↑</a></p>

Similar to how you can quickly plot all columns by passing a `ResultTable` to the `Plot` constructor, you can make a series automatically plot all columns as sub-series by use of the `watchAll(...)` method.

For instance, if we have:

```kotlin
val plot    = Plot("Plot Title")
val results = ResultList("Time", "Voltage", "Current", "Power")
val series  = plot.createSeries()
```

then we can make `series` plot all columns like so:

```kotlin
series.watchAll(results)
```

or, by chaining:

```kotlin
val series = plot.createSeries().watchAll(results)
```

As before, this will plot all but the first column agains the first column. To specify a different column to use on the x-axis just specify the index like so:

```kotlin
val series = plot.createSeries().watchAll(results, 3)
```

### Filtering

<p align="right"><a href="#contents">Top ↑</a></p>

You can specify which points to actually plot from a `ResultTable` by sepcifying a `Predicate` lambda as a filter. For instance, if we have the following:

```kotlin
val plot    = Plot("Plot Title")
val results = ResultList("Time", "Voltage", "Current", "Power")
val series  = plot.createSeries().watch(results, 0, 1)
```

but we wanted our series to only plot rows from `results` where the Power column has a value greater than `25e-3` then we can call `filter(...)` on the series. We need to give this method a lambda function that takes a single row and returns either `true` or `false` depending on whether we want to plot it or not.

Recall that individual rows in a `ResultTable` are represented by `Result` objects and that for a `Result`, `r`, the values inside it are accessed by use of `r.get(columnNo)`. Therefore, if we wanted to check if column 3 is greater than `25e-3` we would have something like `r.get(3) > 25e-3`.

**Java**

```java
series.filter(r -> r.get(3) > 25e-3);
```

**Kotlin**

```kotlin
series.filter { r -> r.get(3) > 25e-3 }
// or
series.filter { it.get(3) > 25e-3 }
```

**Python**

```python
series.filter(lambda r: r.get(3) > 25e-3)
```

As with all these methods, we can chain them:

```kotlin
plot.createSeries()
    .watch(results, 0, 1)
    .filter {r -> r.get(3) > 25e-3};
```

### Plotting Functions of Columns

<p align="right"><a href="#contents">Top ↑</a></p>

Anywhere that you need to specify a column index, you can instead specify a lambda with a single argument (representing a row) that returns a value based on some function of the values in that row.

For instance, if we had:

```kotlin
val results = ResultList("Time", "Voltage", "Current")
```

but we wanted to plot Power vs Time (current times voltage) then we could define this using a lambda that returns `column 1 * column 2`.

Recall that individual rows in a `ResultTable` are represented by `Result` objects and that for a `Result`, `r`, the values inside it are accessed by use of `r.get(columnNo)`. Therefore, if we wanted `column 1 * column 2`, we would have something like `r.get(1) * r.get(2)`.

The exact syntax used to define a lambda function depends on the language you are using. Here's our example written in Java, Kotlin and Python:

**Java**

```java
r -> r.get(1) * r.get(2)
```

**Kotlin**

```kotlin
{ r -> r.get(1) * r.get(2)}
// OR
{ it.get(1) * it.get(2) }
```

**Python**

```python
lambda r: r.get(1) * r.get(2)
```

When using a lambda in place of a column number for a method call, all other columns must be specified this way too. So for our example:

**Java**

```java
series.watch(results, r -> r.get(0), r -> r.get(1) * r.get(2));
```

**Kotlin**

```kotlin
series.watch(results, { r -> r.get(0) }, { r -> r.get(1) * r.get(2) })
// OR
series.watch(results, { it.get(0) }, { it.get(1) * it.get(2) })
```

**Python**

```python
series.watch(results, lambda r: r.get(0), lambda r: r.get(1) * r.get(2))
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
