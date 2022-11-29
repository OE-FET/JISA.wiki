<p align="center"><img width="704" src="https://i.imgur.com/5gavL0C.png"/></p>

# Plots <!-- omit in toc -->

It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

### Contents

1. [Creating a Plot](#creating-a-plot)
2. [Quickly Plotting a ResultTable](#quickly-plotting-a-resulttable)
3. [Data Series](#data-series)
4. [Error Bars](#error-bars)
5. [Plotting Data in a ResultTable](#plotting-data-in-a-resulttable)
   1. [Plotting Two Columns Against Each Other](#plotting-two-columns-against-each-other)
   2. [Two Columns with Error Bars](#two-columns-with-error-bars)
   3. [Split Data into Sub-Series](#split-data-into-sub-series)
   4. [All Columns as Sub-Series](#all-columns-as-sub-series)
   5. [Filtering](#filtering)
   6. [Plotting Functions of Columns](#plotting-functions-of-columns)
6. [Styling Series](#styling-series)
   1. [Series Colour](#series-colour)
   2. [Colour Sequence for Sub-Series](#colour-sequence-for-sub-series)
   3. [Marker Visibility, Shape and Size](#marker-visibility-shape-and-size)
   4. [Line Visibility and Width](#line-visibility-and-width)
7. [Chaining Series Methods](#chaining-series-methods)
8. [Fitted Lines](#fitted-lines)
9. [Working with Large Data-Sets](#working-with-large-data-sets)
10. [Controlling Plots](#controlling-plots)
   1. [Axis Limits](#axis-limits)
   2. [Axis Scaling](#axis-scaling)
   3. [Point Ordering](#point-ordering)
11. [Scale Slider](#scale-slider)
12. [User Interaction](#user-interaction)
13. [Toolbar Buttons](#toolbar-buttons)
14. [Saving Plots](#saving-plots)
15. [Save Buttons](#save-buttons)

## Creating a Plot

<p align="right"><a href="#contents">Top ↑</a></p>

The first thing to do is to create a `Plot` object. This is easily done like so:

**Java**

```java
Plot myPlot = new Plot("Title", "X Label", "Y Label");
```

**Kotlin**

```kotlin
val myPlot = Plot("Title", "X Label", "Y Label")
```

**Python**

```python
myPlot = Plot("Title", "X Label", "Y Label")
```

This will create a plot with the specified title and axis labels. If we now show it like so:

```java
myPlot.show();
```

we will see the following window appear:

<p align="center"><img src="https://i.imgur.com/ZO90XQy.png"/></p>

## Quickly Plotting a ResultTable

<p align="right"><a href="#contents">Top ↑</a></p>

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

## Data Series

<p align="right"><a href="#contents">Top ↑</a></p>

Points on a plot a grouped into different series. Each series in a `Plot` is represented by a `Series` object. To create a new series, call `createSeries()` on the relevant `Plot` object, like so:

**Java**

```java
Series series = myPlot.createSeries()
```

**Kotlin**

```kotlin
var series = myPlot.createSeries()
```

**Python**

```python
series = myPlot.createSeries()
```

You can specify extra options by chaining methods like so:

```java
series.setName("Name")
      .setColour(Colour.TEAL)
      .setLineWidth(2.5)
      .showMarkers(true);
```

In the above example, we have set the name of the series to "My Data", set it to appear teal in colour, set its line width to 2.5 pixels and told it to show markers for each data point.

Since these are chainable, you can call them all in one go when creating the series like so:

```java
Series series = myPlot.createSeries()
                      .setName("Name")
                      .setColour(Colour.TEAL)
                      .setLineWidth(2.5)
                      .showMarkers(true);
```

Now, to add data to the series, use the `addPoint(...)` method like so:

```java
series.addPoint(0, 10);
series.addPoint(1, 42);
series.addPoint(2, 12);
series.addPoint(3, 33);
series.addPoint(4, 95);
series.addPoint(5, 25);
```

The result looks like:

<p align="center"><img src="https://i.imgur.com/k3sPPUJ.png"/></p>

Alternatively:

**Java**

```java
for (double x : Range.linear(0, 2.0 * Math.PI, 100)) {
    series.addPoint(x, Math.sin(x));
}
```

**Kotlin**

```kotlin
for (x in Range.linear(0, 2.0 * PI, 100)) {
    series.addPoint(x, sin(x))
}
```

**Python**

```python
for x in Range.linear(0, 2.0 * PI, 100):
    series.addPoint(x, sin(x))
```

<p align="center"><img src="https://i.imgur.com/68XtLIu.png"/></p>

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

## Plotting Data in a ResultTable

<p align="right"><a href="#contents">Top ↑</a></p>

After creating a series:

```kotlin
val series = plot.createSeries()
```

you can make that series automatically track the contents of a `ResultTable` in a number of different ways. Specifically, you can:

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

**Java Example**

```java
ResultList results = new ResultList("Time", "Voltage", "Current", "Power");
Plot       plot    = new Plot("Plot Title");
Series     series  = plot.createSeries().watch(results, 0, 3);

plot.show();
```

**Kotlin Example**

```kotlin
val results = ResultList("Time", "Voltage", "Current", "Power")
val plot    = Plot("Plot Title")
val series  = plot.createSeires().watch(results, 0, 3)

plot.show()
```

**Python Example**

```python
results = ResultList("Time", "Voltage", "Current", "Power")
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

### Split Data into Sub-Series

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

### All Columns as Sub-Series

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

**Python** (needs to be wrapped in `toEvaluable(...)` for PyJISA)

```python
toEvaluable(lambda r: r.get(1) * r.get(2))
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
series.watch(
    results, 
    toEvaluable(lambda r: r.get(0)), 
    toEvaluable(lambda r: r.get(1) * r.get(2))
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

If the series you are styling has sub-series, then they will also be styled the same way.

### Series Colour

<p align="right"><a href="#contents">Top ↑</a></p>

To set the colour of a series, use `setColour(...)` like so:

```java
series.setColour(Colour.PURPLE);
```

<p align="center"><img src="https://i.imgur.com/kj9pu7g.png"/></p>

### Colour Sequence for Sub-Series

When generating sub-series within a series (for example if using `split(...)` or `watchAll(...)`), they are coloured according to a list of colours. The first sub-series will be the first colour in the list, the second the second in the list etc. When the end of the list is reached, it begins again at the first colour.

To change the contents of this list, use the `setColourSequence(...)` method like so:

```java
series.setColourSequence(colour1, colour2, colour3, etc...);
```

For instance, if we wanted sub-series generated by the series to go blue, green, orange, teal (then back to blue, etc):

```java
series.setColourSequence(Colour.BLUE, Colour.GREEN, Colour.ORANGE, Colour.TEAL);
```

This will immediately update the colours for any existing sub-series as well as making sure any new sub-series are coloured accordingly.

### Marker Visibility, Shape and Size

<p align="right"><a href="#contents">Top ↑</a></p>

We can hide the data point markers like so:

```java
series.showMarkers(false);
```

<p align="center"><img src="https://i.imgur.com/rhggJ0k.png"/></p>

You can also change which symbol is used for the markers like so:

```java
series.setMarkerShape(shape);
series.setMarkerSize(size);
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
series.setMarkerShape(Series.Shape.STAR);
series.setMarkerSize(8.0);

// or, all in one go:
series.setMarkerShape(Series.Shape.STAR).setMarkerSize(8.0);
```

<p align="center"><img src="https://i.imgur.com/UthyUUb.png"/></p>

### Line Visibility and Width

<p align="right"><a href="#contents">Top ↑</a></p>

You can alter the line width using:

```java
series.setLineWidth(15.0);
```

<p align="center"><img src="https://i.imgur.com/9UF0YRX.png"/></p>

To hide the line altogether you can use:

```java
series.showLine(false);
```

<p align="center"><img src="https://i.imgur.com/0dH0fhh.png"/></p>

To make it show again just supply it with `true` instead:

```java
series.showLine(true);
```

## Chaining Series Methods

<p align="right"><a href="#contents">Top ↑</a></p>

All `Series` methods that don't otherwise return any value instead return a self-reference. In basic terms, this means you can chain further method calls onto the end of them like so:

```java
series.setName("My Data Series").setColour(Colour.BLACK).showLine(false);
```

In Java and Kotlin, this is often neater when each chained method is on a new line:

```java
series.setName("My Data Series")
      .setColour(Colour.BLACK)
      .showLine(false);
```

You can chain like this straight after after creating the series too:

```java
Series series = plot.createSeries()
                    .setName("Voltage")
                    .setLineWidth(1.0)
                    .showMarkers(false)
                    .watch(results, 0, 1);
```

This can be a nice way of defining the series in a `Plot` as it reads well and keeps everything to do with the name/style/contents of your series to a single statement.

## Fitted Lines

<p align="right"><a href="#contents">Top ↑</a></p>

Normally, when plotting data, the line drawn between points is simply a linenar interpolation. However, you can tell a series to use a fitted line instead by use of either `polyFit(...)` or the more general `fit(...)` methods.

For instance, if we wanted the line to instead be a third-order polynomial fit:

```java
series.polyFit(3);
```

which would result in something like:

<p align="center"><img src="https://i.imgur.com/tgiFZSe.png"/></p>

This fitting mode will also be applied to any sub-series already existing in your series or any created subsequently:

<p align="center"><img src="https://i.imgur.com/rzQJwbE.png"/></p>

If you want a different fit then you can use the `fit(...)` method instead. This requires a `Fitter` lambda expression which takes the plotted data and returns a `Fit` object. For more information about `Fit` objects and fitting methods, please refer to the "Mathematical Functions and Fittings" page.

Let's say we want to fit a Gaussian to the following points:

<p align="center"><img src="https://i.imgur.com/9VBOtNc.png"/></p>

Recall that a Gaussian fit can be performed by using:

```java
GaussianFit fit = Fitting.gaussianFit(data);
```

Therefore, we would want to give `fit(...)` something like:

**Java**

```java
series.fit(data -> Fitting.gaussianFit(data));
```

**Kotlin**

```kotlin
series.fit { data -> Fitting.gaussianFit(data) }
```

**Python**

```python
series.fit(lambda data: Fitting.gaussianFit(data))
```

Which results in:

<p align="center"><img src="https://i.imgur.com/cR0gGoe.png"/></p>

## Working with Large Data-Sets

<p align="right"><a href="#contents">Top ↑</a></p>

If you are planning on recording a large amount of data, then you may well run into memory issues. For example, if you are using a `ResultList` to store data then each data point will take up space in memory. This issue is compounded if you then plot it because each point on the plot also takes up memory.

For this reason, `JISA` provides the `ResultStream` implementation of the `ResultTable` which instead writes data directly to a file rather than keeping it in memory. However, we will still run into problems if we have too many plotted points. To get around this there are two techniques that you can use on any series:

1. Automatically removing points that are too far from the maximum value
2. Intelligently removing points while retaining the overall shape of the plot

The first is the most simple and can be achieved by using the `setXAutoRemove(...)` and/or `setYAutoRemove(...)` methods. For example, if we wanted all points in the series that are 60 units behind on the x-axis than the maximum x-value then we would write:

```java
series.setXAutoRemove(60.0);
```

This is crude, but effective. If at any point we want to stop this from happening any further we can call:

```java
series.disableXAutoRemove();
```

Likewise for the y-axis we have:

```java
series.setYAutoRemove(60.0);
series.disableYAutoRemove();
```

The more intelligent option of automatically "thinning-out" the number of points can be enabled by use of the `setAutoReduction(...)` method:

```java
series.setAutoReduction(reduceTo, triggerLimit);
```

This will cause points to be algorithmically removed to reduce the total to `reduceTo` every time the total number of points reaches (or exceeds) `triggerLimit`. For example, reduce to 15 points every time we reach 25 or more:

```java
series.setAutoReduction(15, 25);
```

<p align="center"><img src="https://i.imgur.com/WzpIXI5.png"/></p>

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

<p align="center"><img src="https://i.imgur.com/quryVSE.png"/></p>

### Point Ordering

<p align="right"><a href="#contents">Top ↑</a></p>

By default, points added to data series will be ordered by their value on the x-axis. If we were to try and plot a circle like so:

```java
Series data = myPlot.createSeries("Circle");

for (double t : Range.linear(0, 2*Math.PI, 25)) {
    data.addPoint(Math.cos(t), Math.sin(t));
}

myPlot.show();
```

the lines joining the points will be determined by their order on the x-axis, causing it to be drawn like so:

<p align="center"><img src="https://i.imgur.com/8f0Cm7N.png"/></p>

To change this so that the lines connect the dots in the order that they were added, we need to use the `setPointOrdering(...)` method like so:

```java
myPlot.setPointOrdering(Plot.Sort.ORDER_ADDED);
```

which will result in:

<p align="center"><img src="https://i.imgur.com/gYEAJ1R.png"/></p>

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
myPlot.setSliderVisible(true);  // Show slider
myPlot.setSliderVisible(false); // Hide slider
```

The slider will reduce the range of the x-axis to a percentage of the whole range, always ending with the right-most point. This feature is particularly useful for displaying long-term logs allowing the user to focus in on more recent events or an entire history at will.

The result looks like this:

<p align="center"><img src="https://i.imgur.com/RSbBCz0.png"/></p>

When sliding the slider to the left, the x-axis range reduces like so:

<p align="center"><img src="https://i.imgur.com/K9nBlXw.png"/></p>

## User Interaction

<p align="right"><a href="#contents">Top ↑</a></p>

It is possible to let the user manually pan and zoom using their mouse by enabling mouse commands. This can be done by use of:

```java
plot.setMouseEnabled(true);  // Enabled
plot.setMouseEnabled(false); // Disabled
```

When enabled, this lets the user pan by holding `CTRL` while dragging with their primary button (normally left) or by dragging with the middle mouse button. They can zoom by drawing a rectangle by dragging with the secondary/right mouse button and can reset to automatic axis limits by double-clicking.

You can also set what should happen when a user clicks on a data point in a series by using the `setOnClick(...)` method. This takes a lambda (or referenced method) that takes three arguments: x-value, y-value and error-value:

```java
series.setOnClick((x, y, e) -> {
    // Do something here
});
```

For example, if we want clicking a data-point to show an alert detailing the x and y values of the point clicked:

**Java**

```java
series.setOnClick((x, y, e) -> {

    String message = String.format("Point: (%s, %s)", x, y);
    GUI.infoAlert(message);

});
```

**Kotlin**

```kotlin
series.setOnClick { x, y, e ->

    val message = "Point: (%s, %s)".format(x, y)
    GUI.infoAlert(message)

}
```

**Python**

```python
def showPoint(x, y, e):
    message = "Point: (%s, %s)" % (x, y)
    GUI.infoAlert(message)


series.setOnClick(showPoint)
```

## Toolbar Buttons

<p align="right"><a href="#contents">Top ↑</a></p>

You can add toolbar buttons to a plot by use of the `addToolbarButton(...)` method:

```java
plot.addToolbarButton(buttonText, buttonAction);
```

where `buttonText` is the text to be displayed on the button and `buttonAction` is either a lambda function or method reference that will be run when the button is clicked.

For instance, if we wanted to add a button that saves the plot to a fixed file-name when clicked:

**Java**

```java
plot.addToolbarButton("Save", () -> {

    plot.saveSVG("saved-plot.svg");
    GUI.infoAlert("Plot saved!");

});
```

**Kotlin**

```kotlin
plot.addToolbarButton("Save") {

    plot.saveSVG("saved-plot.svg")
    GUI.infoAlert("Plot saved!")

}
```

**Python**

```python
def savePlot():
    plot.saveSVG("saved-plot.svg")
    GUI.infoAlert("Plot saved!")

plot.addToolbarButton("Save", savePlot)
```

Calling `addToolbarButton(...)` returns a `Button` object that represents the button you've just added:

```java
Button button = plot.addToolbarButton(...);
```
x
You can then use this object to do things like remove, hide, disable and change the text on the button:

```java
button.setDisabled(true/false);
button.setVisible(true/false);
button.setText("New Text");
button.remove();
```

## Saving Plots

<p align="right"><a href="#contents">Top ↑</a></p>

Plots can be saved as either png bitmap images, or svg vector graphics.

```java
// As PNG
myPlot.savePNG(fileName, width, height);

myPlot.saveSVG(fileName, width, height);
```

For example, if we had the following plot:

<p align="center"><img src="https://i.imgur.com/qhyyJUL.png"/></p>

and on it we called

```java
myPlot.saveSVG("plot.svg", 600.0, 500.0);
```

then this will save the plot as an SVG file called `plot.svg` with a size of 600x500 that looks like:

<p align="center"><img src="https://gist.githubusercontent.com/WuhrlWuhrd/6855c6841b010b9f75ba9e4e17747592/raw/3966dbe80167303e77fbee13f5c9438d485f69fc/hall.svg"/></p>

## Save Buttons

<p align="right"><a href="#contents">Top ↑</a></p>

You can add a pre-made save button to your plot toolbar by using:

```java
plot.addSaveButton("Button Text");
```

This will add a button to the toolbar with the specified button text that will open a plot save dialogue window when clicked.

<p align="center"><img src="https://i.imgur.com/32jI3n8.png"/></p>