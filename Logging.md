# Logging
Often you will want to create some sort of logging feature for your experiment. For example, if you have a cryostat you may wish to keep a running log of temperature, heater power, flow rate etc. To do this, `JISA` provides multiple tools.

## Streaming Results
The first problem you might imagine when taking a large number of data-points is that we could run out of memory. When using a `ResultList` object, each "row" is stored in memory. To counter this, we use instead a `ResultStream` object which directly writes the data to a file instead of holding it in memory.

Using a `ResultStream` is easy as it is almost identical to a `ResultList`, the only difference is you need to specify where to save the file when you create it:
```java
ResultStream stream = new ResultStream("file.csv", "Time", "Temperature", "Heater");
```
Now you will only be limited by how much space you have on your hard-drive, which is likely to be vastly more than you have available in RAM.

## Repeated Tasks
To take a measurement periodically, what we essentially want is a piece of code to be run periodically independently of the rest of the code. To achieve this, `JISA` provides the `RTask` class. `RTask` works very similarly to `Thread` in that you provide it code to run and then start it, but differs in the fact that you also need to specify how often you want it to run.

To create an `RTask` you do the following:
```java
RTask task = new RTask(interval, () -> {
    // Code to run periodically goes here
});
```
where `interval` is the interval in milli-seconds. After creating the `RTask` you can set it going by use of:
```java
task.start();
```
or stop it with:
```java
task.stop();
```
You can check whether it is currently running or not:
```java
boolean running = task.isRunning();
```
and get how much time has passed since it was started in milliseconds or seconds:
```java
long   milliSeconds = task.getMSecFromStart();
double seconds      = task.getSecFromStart();
```

Now let's look at a complete example:
```java
public class Main {

    private static TController  tc;
    private static ResultStream stream;
    private static RTask        logger;

    public static void main(String[] args) throws Exception {

        // Connect to temperature controller
        tc     = new ITC503(new GPIBAddress(0, 20));

        // Create log
        stream = new ResultStream("log.csv", "Time", "Temperature", "Heater");
        stream.setUnits("s", "K", "%");

        // Create the repeat-task, but don't start it yet
        logger = new RTask(5000, () -> {

            stream.addData(
                logger.getSecFromStart(),
                tc.getTemperature(),
                tc.getHeaterPower()
            );

        });

    }

    public static void startLog() {
        logger.start();
    }

    public static void stopLog() {
        logger.stop();
    }

}
```
In the above example, when `Main.startLog()` is called, the code inside the `RTask` will be run every 5 seconds (5000 milliseconds). Each time this happens we log the temperature (`tc.getTemperature()`) and heater power (`tc.getHeaterPower()`) being reported by the temperature controller `tc` along with the number of seconds since the log was started by use of `logger.getSecFromStart()`.

## Plot Limits
You may also wish to show a plot for your log. In general this could lead to the out of memory problem returning since each point on the plot would take up space in RAM. To get around this, you can specify a limit on the range of the x-axis. Doing so will remove point that are more than a given distance away from the latest point.

For example, in `public static void main(...)`:
```java
Plot tempPlot = new Plot("Temperature Log", stream, 0, 1);
tempPlot.setMaxRange(24 * 60 * 60); // 30 minutes
tempPlot.showMarkers(false);
tempPlot.show();
```
Here we have set the range to be `24 * 60 * 60` seconds, ie 24 hours. The units here are seconds because the value we are plotting on the x-axis is in seconds. The result of this is that the plot will show, at most, data from the previous 24 hours. So at any one time, only 24 hours worth of points (at most) will be stored in RAM. We have also use `showMarkers(false)` to disable the marker symbols on the plot, so only the line is plotted.

## Full Example with GUI
Now, using what we've covered, let's create a full example of a temperature logger using GUI components.

```java
public class Main extends GUI {

    private static TController  tc;
    private static ResultStream stream;
    private static RTask        logger;

    public static void main(String[] args) throws Exception {

        // Connect to temperature controller
        tc     = new ITC503(new GPIBAddress(0, 20));

        // Create log
        stream = new ResultStream("log.csv", "Time", "Temperature", "Heater");
        stream.setUnits("s", "K", "%");

        // Create the repeat-task, but don't start it yet
        logger = new RTask(5000, () -> {

            stream.addData(
                logger.getSecFromStart(),
                tc.getTemperature(),
                tc.getHeaterPower()
            );

        });

        // Create plots
        Plot tempPlot = new Plot("Temperature", stream, 0, 1);
        Plot heatPlot = new Plot("Heater", stream, 0, 2);

        // Put plots in grid
        Grid grid     = new Grid("Log", tempPlot, heatPlot);

        // Set range to 24 hours for both, hide markers
        tempPlot.setMaxRange(24 * 60 * 60);
        heatPlot.setMaxRange(24 * 60 * 60);
        tempPlot.showMarkers(false);
        heatPlot.showMarkers(false);

        // Add toolbar buttons to start and stop the logger
        grid.addToolbarButton("Start", Main::startLog);
        grid.addToolbarButton("Stop", Main::stopLog);

        // Show the grid
        grid.show();

    }

    public static void startLog() {
        // Clear the log before starting
        stream.clear();
        logger.start();
    }

    public static void stopLog() {
        logger.stop();
    }

}
```
This will result in a GUI that looks like this:

[![](https://i.imgur.com/X98OjYE.png)](https://i.imgur.com/X98OjYE.png)

After clicking "Start":

[![](https://i.imgur.com/RkY0oaX.png)](https://i.imgur.com/RkY0oaX.png)