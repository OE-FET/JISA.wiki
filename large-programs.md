![](https://i.imgur.com/OOYfBzf.png)

# Making Large Control Programs

If you are intending on making a full-on control program for a set-up, it is often helpful to stick to some guide-lines in terms of what it should contains and how it's laid-out.

On this page we shall cover these concepts along with an example program which we will write in Kotlin.

## Extending GUI Classes

The first thing to understand is the idea of extending the existing GUI classes to create our own, custom, GUI elements. In-particular by using the container classes like `Grid` and `Tabs`. In essence this will let you create a window/tab and have it completely defined within its own class thus breaking up your code into manageable chunks.

For example, if we wanted a window that contains a set of elements in a `Grid`, then we could extend the `Grid` class like so:

```kotlin
class MyGrid : Grid("My Grid", 2) {

}
```

In this example, the class `MyGrid` will be a `Grid` titled "My Grid" with 2 columns. That is if we were now to create a `MyGrid` object and call `show()` on it:

```kotlin
val myGrid = MyGrid()
myGrid.show()
```

we would get a blank window titled "My Grid", just as if we have created a grid with that name and shown it:

```kotlin
val myGrid = Grid("My Grid", 2)
myGrid.show()
```

You can then store elements as class variables and then add them to the grid when it is created inside an `init { }` block like so:

```kotlin
class MyGrid : Grid("My Grid", 2) {

  val plot  = Plot("Plot of Results", "X", "Y")
  val table = Table("Table of Results")

  init {
    addAll(plot, table)
  }

}
```

Now, `MyGrid` objects will be a `Grid` containing a `Table` and `Plot`. Basically we have created a new GUI element by combining the standard ones.

Showing it as before would give us:

![](https://i.imgur.com/s4YPe5i.png)

## Instrument Connections

The first tab to create is normally one to allow connections to your instruments to be configured and made. As usual, let's start by extending `Grid`:

```kotlin
class Connections : Grid("Connections", 2) {

}
```

Now, we want to add `InstrumentConfig` elements to this `Grid` to represent each instrument connection that we want to form. For instance, if we want two `SMU`s, a `TC`, and a `LockIn`:

```kotlin
class Connections : Grid("Connections", 2) {

  // Create each element that we want to add to the grid
  val smu1   = InstrumentConfig.SMU("SMU 1")
  val smu2   = InstrumentConfig.SMU("SMU 2")
  val tc     = InstrumentConfig.TC("Temperature Controller")
  val lockIn = InstrumentConfig.LockIn("Lock-In Amplifier")

  // Add them all to this grid when created
  init {
    addAll(smu1, smu2, tc, lockIn)
  }

}
```

If we were to create a `Connections` element now and `show()` it:

```kotlin
val connections = Connections()
connections.show()
```

we would get:

![](https://i.imgur.com/kwuB8cs.png)

## Instrument Configuration

The next element you will likely want to create is one to configure which instrument and which channel on which instrument is used for what purpose. From our previous example, we have two `SMU` connections. Let's say that this is because we want an SMU channel to be connected to source-drain and one to be connected to source-gate. This means that we might need up to two SMUs connected if they both only have one channel.

However, the user could also connect up one two-channeled SMU and use that. To enable this we create `SMUConfig` elements, which will allow the user to select which SMU to use, which channel (if applicable) and set the voltage/current compliance limits on that channel.

When created, we will require this element to take the `Connections` tab as an argument because it will need to access the connections we stored in it.

```kotlin
class Configs(connections: Connections) : Grid("Configuration", 2) {

  // SMU config that can use either of the SMU connections we defined in `Connections`
  val sdSMU = SMUConfig("Source-Drain", connections.smu1, connections.smu2)
  val sgSMU = SMUConfig("Source-Gate", connections.smu1, connections.smu2)

  // TC config that can use either of the TC connections we defined in `Connections`
  val tc    = TCConfig("Temperature Control", connections.tc)

  // Add all elements to this grid when it is created
  init {
    addAll(sdSMU, sgSMU, tc)
  }

}
```

Creating and showing:

```kotlin
val connections = Connections()
val configs     = Configs(connections)

configs.show()
```

![](https://i.imgur.com/jIeWb4t.png)

## Logger and Dashboard

You will normally want to monitor the various parameters in your experiment when running. Therefore you will want to have a logger running in the background, periodically logging important quantities and live-plotting them in a convenient dashboard type tab.

To do this, we will need to not just extend `Grid` by adding elements but also by adding an extra two methods to start and stop the logger: `startLog()` and `stopLog()`.

```kotlin
class Dashboard : Grid("Dashboard", 3) {

  val sdVPlot = Plot("Source-Drain Voltage")
  val sdIPlot = Plot("Source-Drain Current")
  val sgVPlot = Plot("Source-Gate Voltage")
  val sgIPlot = Plot("Source-Gate Current")
  val tPlot = Plot("Temperature")
  val fPlot = Plot("Frequency")

  val plots = arrayOf(sdVPlot, sdIPlot, sgVPlot, sgIPlot, tPlot, fPlot)

  var rTask = RTask(2000) { t -> }
  var log: ResultTable = ResultList("")

  init {

    addAll(sdVPlot, sdIPlot, sgVPlot, sgIPlot, tPlot, fPlot)

    for (plot in plots) {
        plot.showLegend(false)
    }

  }

  // We will call this function when we want to start a log
  fun startLog(file: String, sdSMU: SMU, sgSMU: SMU, tc: TC, lock: LockIn) {

    // Create a new log file
    log = ResultStream(
      file,
      Col("Time", "s"),
      Col("SDV", "V"),
      Col("SDI", "A"),
      Col("SGV", "V"),
      Col("SGI", "A"),
      Col("T", "K"),
      Col("f", "Hz")
    )

    // Clear all the plots of any old data
    for (plot in plots) {
      plot.clear()
    }

    // Tell the plots to watch the log file
    sdVPlot.watchList(log, 0, 1)
      .showMarkers(false)
      .setColour(Colour.ORANGE)

    sdIPlot.watchList(log, 0, 2)
      .showMarkers(false)
      .setColour(Colour.TEAL)

    sgVPlot.watchList(log, 0, 3)
      .showMarkers(false)
      .setColour(Colour.PURPLE)

    sgIPlot.watchList(log, 0, 4)
      .showMarkers(false)
      .setColour(Colour.RED)

    tPlot.watchList(log, 0, 5)
      .showMarkers(false)
      .setColour(Colour.BLUE)

    fPlot.watchList(log, 0, 6)
      .showMarkers(false)
      .setColour(Colour.CORNFLOWERBLUE)

    // Create a new repeat-task to take log measurements every 2 seconds
    rTask = RTask(2000) { t ->

      log.addData(
          t.getSecFromStart(),
          sdSMU.getVoltage(),
          sdSMU.getCurrent(),
          sgSMU.getVoltage(),
          sgSMU.getCurrent(),
          tc.getTemperature(),
          lock.getFrequency()
      )

    }

    // Start the logger!
    rTask.start()

  }

  fun stopLog() {
    rTask.stop()
    log.finalise()
  }

}
```

![](https://i.imgur.com/ucSZOVp.png)

## Measurement Class

Now is a good time to create your measurement class. For example, let's say we want to perform output curve measurements. To do this, create a class that extends `Measurement`:

```kotlin
class MyMeasurement : Measurement() {...}
```

By extending `Measurement`, you will be required to provide the following `override` functions in your class:

```kotlin
class MyMeasurement : Measurement() {

  override fun run() {
    // Code to run the measurement goes here
  }

  override fun onFinish() {
    // This is called when the measurement finishes, regardless of error
  }

  override fun onInterrupt() {
    // This is only called if the measurement is manually interrupted, afterwards onFinish() is called
  }

  override fun getColumns() : Array<Col> {
    // This should return the columns for the ResultTable of this measurement
  }

}
```

By extending the `Measurement` class we get a lot of functionality for free. We can call `getResults()` to retrieve the currently used `ResultTable` for measurement results as well as use the included `sleep(...)` method for delays that includes a proper treatment of interrupts (allowing you to program a "Stop" or "Cancel" button to end a measurement early).

If we wanted this to run conductivity measurements, I would require it to be given an `SMU` when created and then use that `SMU` in `run()` to perform the measurement:

```kotlin
class Conductivity(val smu : SMU) : Measurement() {

  override fun run() {

    val results = getResults()

    smu.setVoltage(0.0)
    smu.turnOn()

    for (v in Util.makeLinearArray(0.0, 10.0, 11)) {
      smu.setVoltage(v)
      sleep(500)
      results.addData(smu.getVoltage(), smu.getCurrent())
    }

    smu.turnOff()

  }

  override fun onFinish() {
    smu.turnOff()
  }

  override fun onInterrupt() {
    println("Measurement Interrupted")
  }

  override fun getColumns() : Array<Col> {

    return arrayOf(
      Col("Voltage", "V"),
      Col("Current", "A")
    )

  }

}

```

Then we could use it like so:

```kotlin
val smu          = K2450(GPIBAddress(24))
val conductivity = Conductivity(smu)
val results      = conductivity.getResults()
val plot         = Plot("Conductivity", results)

conductivity.performMeasurement()

if (conductivity.wasStopped()) {
  // Measurement was stopped early
} else {
  // Measurement completed fully
}
```

If you wanted to make a button to stop the measurement then you need only make it call:

```kotlin
conductivity.stop()
```
