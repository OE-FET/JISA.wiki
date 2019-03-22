# Logging
Often you will want to create some sort of logging feature for your experiment. For example, if you have a cryostat you may wish to keep a running log of temperature, heater power, flow rate etc. To do this, `JISA` provides multiple tools.

### Contents
1. [Streaming Results](#streaming-results)
2. [Repeated Tasks](#repeated-tasks)
3. [Plot Limits](#plot-limits)
4. [Full Example with GUI](#full-example-with-gui)

## Streaming Results
<p align="right"><a href="#logging">Top ↑</a></p>

The first problem you might imagine when taking a large number of data-points is that we could run out of memory. When using a `ResultList` object, each "row" is stored in memory. To counter this, we use instead a `ResultStream` object which directly writes the data to a file instead of holding it in memory.

Using a `ResultStream` is easy as it is almost identical to a `ResultList`, the only difference is you need to specify where to save the file when you create it:

**Java**
```java
ResultTable stream = new ResultStream("file.csv", "Time", "Temperature", "Heater");
```
**Python**
```python
stream = ResultStream("file.csv", ["Time", "Temperature", "Heater"])
```
Now you will only be limited by how much space you have on your hard-drive, which is likely to be vastly more than you have available in RAM.

When you are finished making additions and changes to the `ResultStream` you can release any resources it's holding open (ie the file) by using:
```java
stream.finalise();
```
Calling `finalise()` on a `ResultTable` object causes it to become read-only and cannot be undone.

## Repeated Tasks
<p align="right"><a href="#logging">Top ↑</a></p>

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
<p align="right"><a href="#logging">Top ↑</a></p>

As discussed on the [Plots](./Plots#working-with-large-data-sets) page, you can set a plot `Series` to limit the number of data-points it displays on-screen (and thus holds in memory). You can get it to do this by either:
* Intelligently reduce the number of points to a given value when exceeding a given count whilst retaining shape
* Removing points that are further away from the greatest point than a given range
or a combination of both.

```java
Series data = ...;

// Reduce to 40points every time we hit 80 points or more
data.setAutoReduction(40, 80)

// Remove points that are 50.0 away on the x-axis from the
// greatest x-value
data.setXAutoRemove(50.0);
```

![](https://i.imgur.com/6UvXhgp.png)

## Full Example with GUI
<p align="right"><a href="#logging">Top ↑</a></p>

Now, using what we've covered, let's create a full example of a temperature logger using GUI components.

**Java**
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
        Plot tempPlot = new Plot("Temperature", "Time [s]", "Temperature [K]");
        Plot heatPlot = new Plot("Heater", "Time [s]", "Heater [%]");

        Series tSeries = tempPlot.watchList(stream, 0, 1, "Data", Color.RED);
        Series hSeries = heatPlot.watchList(stream, 0, 2, "Data", Color.RED);

        // Put plots in grid
        Grid grid     = new Grid("Log", tempPlot, heatPlot);

        // Set range to 24 hours for both, hide markers
        tSeries.setXAutoRemove(24 * 60 * 60);
        hSeries.setXAutoRemove(24 * 60 * 60);
        tSeries.showMarkers(false);
        hSeries.showMarkers(false);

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
**Python**
```python
tc     = None;
stream = None;
logger = None;

def doLog():
    stream.addData([
        logger.getSecFromStart(),
        tc.getTemperature(),
        tc.getHeaterPower()
    ])

def startLog():
    logger.start()

def stopLog():
    logger.stop()

def main():
    
    global tc
    global stream
    global logger

    GUI.startGUI()

    tc     = ITC503(GPIBAddress(0,20))
    stream = ResultStream("log.csv", ["Time", "Temperature", "Heater"])
    stream.setUnits(["s", "K", "%"])
    logger = RTask(5000, doLog)

    tempPlot = Plot("Temperature", "Time [s]", "Temperature [K]")
    heatPlot = Plot("Heater", "Time [s]", "Heater [%]")

    tSeries = tempPlot.watchList(stream, 0, 1, "Data", Color.RED)
    hSeries = heatPlot.watchList(stream, 0, 2, "Data", Color.RED)

    # Put plots in grid
    grid     = Grid("Log", [tempPlot, heatPlot])

    # Set range to 24 hours for both, hide markers
    tSeries.setXAutoRemove(24 * 60 * 60)
    hSeries.setXAutoRemove(24 * 60 * 60)
    tSeries.showMarkers(False)
    hSeries.showMarkers(False)

    # Add toolbar buttons to start and stop the logger
    grid.addToolbarButton("Start", startLog)
    grid.addToolbarButton("Stop", stopLog)

    # Show the grid
    grid.setExitOnClose(True)
    grid.show()

main()
```
This will result in a GUI that looks like this:

[![](https://i.imgur.com/OnoFHts.png)](https://i.imgur.com/OnoFHts.png)

After clicking "Start":

[![](https://i.imgur.com/Mfe96EP.png)](https://i.imgur.com/Mfe96EP.png)