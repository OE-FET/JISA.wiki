# GUI Basics
This page is to give you an overview of how to build a simple GUI to observe the progress, and potentially control your experiment.

In general, you can build up a GUI using JISA by using pre-defined GUI elements or "blocks" which you can either have appear on the screen independently, or grouped together in a grid. They mostly centre around displaying the contents of a `ResultList` object so if you haven't done so already, take a look at the [Result Handling Basics](./Guide:-Result-Handling-Basics) page.

<aside class="notice">
Note that data shown in these examples is all completely ficticious, mostly radomly generated since I didn't have any instruments connected to perform actual measurements.
</aside>

## Set-Up
If you want to use GUI elements in your application you will need to first make a small change to you `Main` class. Specifically you will need to make it extend `GUI`, so that it now looks like:
```Java
public class Main extends GUI {

  public static void run() throws Exception {

  }

  public static void main() {

    try {
      run();
    } catch (Exception e) {
      Util.exceptionHandler(e);
    }

  }

}
```
The reason for this that GUIs operate on a different set of principles to command-line driven programs. They have to keep running waiting for the user to do something (like click a button) and not just quit when it has reached the end of whatever code it is currently running. By extending `GUI` we ensure that the program keeps running so long as there is a window open.

Alternatively you can start and stop the GUI thread manually like so:

```java
public class Main {

  public static void run() throws Exception {

    GUI.startGUI();
    
    // Code goes here

    GUI.stopGUI();

  }

  public static void main() {

    try {
      run();
    } catch (Exception e) {
      Util.exceptionHandler(e);
  
```
this way, the GUI thread will keep going until `GUI.stopGUI()` is called. Trying to use any GUI elements before `GUI.startGUI()` is called or after `GUI.stopGUI()` will cause an exception.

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

[![](https://i.imgur.com/dRtnAS7.png)](https://i.imgur.com/dRtnAS7.png)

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

[![](https://i.imgur.com/nH41WSU.png)](https://i.imgur.com/nH41WSU.png)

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

[![](https://i.imgur.com/pM3wBsd.png)](https://i.imgur.com/pM3wBsd.png)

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

[![](https://i.imgur.com/xm4koZD.png)](https://i.imgur.com/xm4koZD.png)

<table>
    <thead>
    <tr style="background-color: none;">
        <th>Code</th>
        <th>Result</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>
            <pre lang="java">bar.setProgress(1,10);</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/ER0fx2t.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">bar.setProgress(5,10);
bar.setStatus("Half way there!");</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/842BmGu.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">bar.setProgress(10,10);
bar.setStatus("All done!");</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/ZkIq7Gu.png"/>
        </td>
    </tr>
    </tbody>
</table>

## Class and Scope
When writing a GUI for your experiment, it is often needed to consider the fact that your code is written inside a static method inside a class. Normally, this class will be called `Main` and the method that you're writing your code in is called `main()` or `run()`.

## Grid
If you have multiple GUI elements, it can be annoying to have each in a separate window. To remedy this, JISA provides the `Grid` class. This will take other GUI elements at display them in a signal window, in a tiled formation. This is done very easily like so:
```Java
// Create list to store results
ResultList list = new ResultList("Frequency", "Voltage", "Current");
list.setUnits("Hz", "V", "A");

// Create GUI elements, but don't show() them yet
Table    table = new Table("Results", list);
Plot     plot  = new Plot("Results", list, 1, 2);
Progress prog  = new Progress("Experiment Progress");

// Create a grid, adding the elements in order
Grid grid  = new Grid("Experiment Status", prog, table, plot);

// Show the grid to show all the elements in the grid
grid.show();
```
The results of which looks like:

[![](https://i.imgur.com/ssU4jHh.png)](https://i.imgur.com/ssU4jHh.png)

A `Grid` is also a good way of creating a GUI to control your experiment. You can add bottons to the top of the grid in a toolbar by using the `addToolbarButton(...)` method. Clearly you will need to define what you want the program to do when the button is clicked. This can be done in a couple of different ways. The first is to directly write the code you want to run when clicked like so:
```Java
grid.addToolbarButton("Button Text", () -> {
  // Code to run when button is clicked goes here
});
```
(the `() -> {}` is called a lambda expression)

Alternatively, if you have a function defined somewhere and you want it to run that when clicked you can simply write its name (including class name) like so:
```Java
public class Main extends GUI {

  public static void run() {
    ...
    grid.addToolbarButton("Button Text", Main::doTheThing);
  }

  public static void doTheThing() {
    // The thing is done here
  }

  ...

}
```
The end result looks like this:

[![](https://i.imgur.com/AscpovJ.png)](https://i.imgur.com/AscpovJ.png)

As an example, let's look at how we'd go about making a GUI much like the one above that only causes the experiment to start when the button is pressed:

```Java

public class Main extends GUI {

  // Declare variable up here so that it's accessible in all methods
  static ResultList list;
  static Progress   bar;
  static Table      table;
  static Plot       plot;
  static Grid       grid;
  static SR830      lockIn;
  static K2450      smu;

  public static void run() throws Exception {

    lockIn = new SR830(new GPIBAddress(0,30));
    smu    = new K2450(new GPIBAddress(0,15));

    list  = new ResultList("Frequency", "Voltage", "Current");
    list.setUnits("Hz", "V", "A");

    bar   = new Progress("Experiment Progress");
    table = new Table("Results", list);
    plot  = new Plot("Plot of Results", list, 1, 2);
    grid  = new Grid("Experiment Control", bar, table, plot);

    grid.addToolbarButton("Start", Main::startExperiment);
    grid.show();

  }

  public static void startExperiment() throws Exception {

    // Take 10 readings
    for (int i = 0; i < 10; i++) {

      list.addData(
        lockIn.getFrequency(),
        smu.getVoltage(),
        smu.getCurrent()
      );

      bar.setProgress(i+1,10);

    }

  }

  public static void main() {

    try {
      run();
    } catch (Exception e) {
      Util.exceptionHandler(e);
    }

  }

}
```
Before pressing the button:

[![](https://i.imgur.com/clenjrY.png)](https://i.imgur.com/clenjrY.png)

After pressing the button:

[![](https://i.imgur.com/X1Ixz27.png)](https://i.imgur.com/X1Ixz27.png)

## Dialogue Boxes
Fancy making your application work like a mid-2000s website with endless pop-ups? Well then, look no further! You can make a variety of different dialog alert boxes pop-up very simply by use of the `GUI` class like so:
```java
// Error message
GUI.errorAlert("Window Title", "Message Title", "Message Content");

// Information message
GUI.infoAlert("Window Title", "Message Title", "Message Content");

// Warning message
GUI.warningAlert("Window Title", "Message Title", "Message Content");
```
Each one of these will halt your code until the user presses "Okay".

You can also ask for confirmation with `confirmWindow(...)` like so:
```java
boolean result = GUI.confirmWindow("Window Title", "Message Title", "Message Content");

if (result) {
    // User pressed "Okay"
} else {
    // User pressed "Cancel"
}
```
<table>
    <thead>
    <tr style="background-color: none;">
        <th>Method</th>
        <th>Result</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>
            <pre lang="java">GUI.errorAlert(...);</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/hwLaSBf.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">GUI.infoAlert(...);</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/Pit613c.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">GUI.warningAlert(...);</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/GovHleD.png"/>
        </td>
    </tr>
    <tr>
        <td>
            <pre lang="java">GUI.confirmWindow(...);</pre>
        </td>
        <td>
            <img src="https://i.imgur.com/wQlJMDx.png"/>
        </td>
    </tr>
    </tbody>
</table>

You can also use the `GUI` class to create a browser window to select a VISA instrument like so:
```java
InstrumentAddress address = GUI.browseVISA();
```
This will create a window that looks like:

[![](https://i.imgur.com/sDp1e77.png)](https://i.imgur.com/sDp1e77.png)

Clicking on one of the `Select >` buttons will return the VISA address object of that instrument. Clicking `cancel` will cause it to return `null`.