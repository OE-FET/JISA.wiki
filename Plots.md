# Plots
It is often the case that you will want to plot experimental measurements as they are being taken. To allow this, `JISA` provides the `Plot` class as part of its `GUI` package.

This offers a straight-forward means of creating, managing and displaying plots.

## Creating a Plot
The first this to do is to create a `Plot` object. This is easily done like so:
```java
Plot myPlot = new Plot("Title", "X Label", "Y Label");
```
This will create a plot with the specified title and axis labels. If we now show it like so:
```java)
myPlot.show();
```
we will see the following window appear:
![](https://i.imgur.com/rG8uJjP.png)

## Adding Data Manually
We can now start adding data. To do this, we need to first create a series to add data to like so:
```java
Series mySeries = myPlot.createSeries("Name", Color.TEAL);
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
```java
double[] values = Util.makeLinearArray(0, 2.0*Math.PI, 100);

for (double x : values) {
    mySeries.addPoint(x, Math.sin(x));
}
```

![](https://i.imgur.com/68XtLIu.png)

## Adding Data from ResultTable Objects


## Styling Series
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

You can set the width to 0 to hide the line, or use the method:
```java
mySeries.hideLine();
```

![](https://i.imgur.com/0dH0fhh.png)

## Working with Series
Series also allow you to do a few more things. If you want to clear all data points from a series at any time, use the `clear()` method like so:
```java
mySeries.clear();
```
This will clear out the points, making them disappear from the plot.

You can also impose a limit on the number of data-points to display on the plot at any given time, this is useful for when you have a large amount of data to show.
```java
mySeries.setMaxPoints(1000);
```
In this example, we have set the limit to be 1000 points. Thus, when we try to add our 1001st point, the plot will hide points so that there are never more than 1000 points visible.