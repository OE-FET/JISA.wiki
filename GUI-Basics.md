# GUI Basics
This page is to give you an overview of how to build a simple GUI to observe the progress, and potentially control your experiment.

In general, you can build up a GUI using JISA by using pre-defined GUI elements or "blocks" which you can either have appear on the screen independently, or grouped together in a grid. They mostly centre around displaying the contents of a `ResultList` object so if you haven't done so already, take a look at the [Result Handling Basics](Result-Handling-Basics) page.

## Table
The simplest of these GUI elements is `Table`. This is a window that will display the contents of a `ResultList` object in real-time as a table. Let's say we have a `ResultList` object called `list`,
```Java
ResultList list = new ResultList("Frequency", "Voltage", "Current");
list.setUnits("Hz", "V", "A");
```
then we can create a `Table` to display its contents like so:
```Java
Table table = new Table("My Results", list);
```
Now that the `Table` is created, we can make it show itself by use of `show()`:
```Java
table.show();
```
then to temporarily hide it:
```Java
table.hide();
```
and to permanently close it:
```Java
table.close();
```
The result looks like this:

![](https://i.imgur.com/dRtnAS7.png)

This table updates automatically every time something new is added to our `ResultList`, so it gives us a real-time view of our results.
## Plot
Perhaps the coolest of them all is the plot element. This will plot one column of the `ResultList` against another, displaying updates in real-time with some nifty animations.

Let's assume the same `ResultList` as before:
```Java
ResultList list = new ResultList("Frequency", "Voltage", "Current");
list.setUnits("Hz", "V", "A");
```
Then if we do
```Java
Plot plot = new Plot("My Plot Title", list);
plot.show();
```
like with `Table` we will get a plot of the first two columns (ie Frequency on the x-axis and Voltage on the y-axis). To specify different columns you just need to provide their column number. For example, to plot Current against Voltage:
```Java
Plot plot = new Plot("My Plot Title", list, 1, 2);
```
This results in a plot like this:

![](https://i.imgur.com/nH41WSU.png)

Alternatively, if you want to plot multiple things, you can create the `Plot` like so:
```Java
Plot plot = new Plot("My Plot Title", "X-Axis Label", "Y-Axis Label");
```
Then add each data series manually:
```Java
plot.watchList(list, 1, 2, "Current", Color.RED);
plot.watchList(list, 1, 0, "Frequency", Color.BLUE);
```
This will tell the `Plot` to plot Current vs Voltage in red labelled as "Current" in the legend, and Frequency vs Voltage in blue labelled as "Frequency" in the legend.

![](https://i.imgur.com/pM3wBsd.png)

## Progress
In many cases, it is useful to display the current progress of an operation by use of a progress bar. This is easily implemented using JISA by use of the `Progress` class. Simple create a `Progress` object and `show()` it like so:
```Java
Progress bar = new Progress("Title Goes Here");
bar.show();
```
then at any point you can update its value like so:
```Java
bar.setProgress( value, maxValue );
```
You can also change the title at any time by use of:
```Java
bar.setTitle("New Title");
```
and add an extra message to show underneath the bar (ie to tell the user what is currently happening) by use of:
```Java
bar.setStatus("Measuing voltage...");
```
To see this, consider the following code:
```Java
Progress bar = new Progress("Current Progress");
bar.setStatus("This is a demo");
bar.setProgress(0,10);
bar.show();
```
This results in

![](https://i.imgur.com/xm4koZD.png)

<table>
    <thead>
    <tr>
        <th>Code</th>
        <th>Result</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>
            <pre lang="java">
bar.setProgress(1,10);
            </pre>
        </td>
        <td>
            <img src="https://i.imgur.com/ER0fx2t.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">
bar.setProgress(5,10);
bar.setStatus("Half way there!");
            </pre>
        </td>
        <td>
            <img src="https://i.imgur.com/842BmGu.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">
bar.setProgress(10,10);
bar.setStatus("All done!");
            </pre>
        </td>
        <td>
            <img src="https://i.imgur.com/ZkIq7Gu.png"/>
        </td>
    </tr>
    </tbody>
</table>
