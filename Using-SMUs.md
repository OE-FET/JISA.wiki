# Using SMUs
This is a guide to using the standard implementation of SMUs within JISA, including Multi-Channel SMUs. Specifically, we shall cover:
* [Operating Principles](#operating-principles)
* [Averaging](#averaging-filtering)
* [Integration Time](#integration-time)
* [Ranges and Limits](#ranges-and-limits)
* [Terminals Selection](#terminals-selection)
* [Sweeps](#sweeps)
* [Multi-Channel SMU Basics](#multi-channel-smu-basics)
* [Sweeps with MCSMUs](#sweeps-with-mcsmus)
* [Treating a Single MCSMU as Separate SMUs](#treating-a-single-mcsmu-as-separate-smus)
* [Treating Multiple SMUs as a Single MCSMU](#treating-multiple-smus-as-a-single-mcsmu)
* [Example: Sweeping a Resistor](#example-program-sweeping-a-resistor)
* [Example: In Python](#example-in-python)

## Operating Principles
Whilst each model of SMU will have its own way of operating at a hardware level, the JISA library aims to provide a common interface for all devices. As such, all SMUs when controlled through JISA have the same operating principles, be they reflected in the hardware or simulated at the software level.

These principles are fairly straight-forward. The first is the nature of configuring the SMUs output. Let's examine this with the help of an example:
```java
SMU smu = new K236(new GPIBAddress(0,16));
smu.turnOff();
smu.setVoltage(5.0);
smu.setCurrent(50e-3);
```
The first thing we do after connecting to the SMU is make sure it is "turned off" by using `turnOff()`, ignore this for now. We then tell it to source 5 V but then tell it to source 50 mA. The end result is that it will source 50 mA. Using `setVoltage(...)` or `setCurrent(...)` will switch its sourcing mode to the relevant quantity. In effect `setCurrent(50e-3)` caused our SMU to disregard the previous `setVoltage(5.0)`. This is how the output of the SMU is configured.

The second thing to realise is that the SMU will not output/source anything until it has been "turned on". This is why we began by making sure the SMU was "turned off" so that our settings were not immediately applied. Thus the full code to source 50 mA would be:
```java
SMU smu = new K236(new GPIBAddress(0,16));
smu.turnOff();
smu.setCurrent(50e-3);
smu.turnOn();
```

So important points to remember:
* Setting voltage or current will cause it to switch to that source mode and disregard any previous `setVoltage`/`setCurrent` calls
* Nothing will be output until the SMU has been put in an "on" state, regardless of whether the SMU in question actually has this ability in hardware.

Measuring either voltage or current is performed using the `getVoltage()` and `getCurrent()` methods like so:
```java
double voltage = smu.getVoltage();
double current = smu.getCurrent();
```
This is regardless of whichever source-mode the SMU is currently in. If you are sourcing voltage, then `getCurrent()` will return the measured current value and `getVoltage()` will return the applied voltage value.

Alternatively you can use the "sourced" and "measured" quantities instead of "voltage" and "current":
```java
// Set to voltage source mode
smu.setSource(SMU.Source.VOLTAGE);     

// Set sourced quantity to 5.0 (ie 5 V in this case, 5 A if it were current) 
smu.setBias(5.0);

// Returns the value of the quantity being sourced
double voltage = smu.getSourceValue();

// Returns the value of the quantity being measured
double current = smu.getMeasureValue();
```

If you need to switch between two-wire and four-wire measurements (sometimes called "local" and "remote" mode respectively) then use the following:
```java
smu.useFourProbe(true);   // Four wires
smu.useFourProbe(false);  // Two wires

boolean fourProbes = smu.isUsingFourProbe();
```
## Averaging (Filtering)
Most SMUs will offer a means of averaging over multiple measurements. With `JISA` you can configure this using:
```java
smu.setAverageCount(n);            // Set number of measurements to average over
smu.setAverageMode(SMU.AMode....); // Set averaging method
```
All `SMU` classes provide five averaging methods:
```java
SMU.AMode.NONE
SMU.AMode.MEAN_REPEAT
SMU.AMode.MEAN_MOVING
SMU.AMode.MEDIAN_REPEAT
SMU.AMode.MEDIAN_MOVING
```
In this context `REPEAT` means each average takes `n` new measurements to average over each time, whereas `MOVING` means that only one new measurement is taken each time, using the previous `n-1` measurements for the average. `MEAN` and `MEDIAN` refer to taking either the mean or median average respectively.

All `SMU` classes will offer these modes regardless of whether the SMU itself can perform these averaging types. In the case of an SMU not being able to, it is simulated in software (ie the computer will take `n` measurements and perform the average itself).

You can check on the current averaging status of the `SMU` with the following two methods:
```java
int       count      = smu.getAverageCount();
SMU.AMode mode       = smu.getAverageMode();
```
Now for some examples. Let's say you don't want any averaging:
```java
smu.setAverageMode(SMU.AMode.NONE);
```
Moving mean with 5 samples:
```java
smu.setAverageCount(5);
smu.setAverageMode(SMU.AMode.MEAN_MOVING);
```

## Integration Time
Most SMUs offer a means of setting the width of their measurement aperture in time, aka their integration time. Most modern SMUs provide this as a multiple or fraction of one power-line cycle whilst older SMUs (such as the Keithley 236) offer only a few discrete options.

The integration time of an SMU can be set and queried in `JISA` using the following methods:
```java
smu.setIntegrationTime(seconds);
double seconds = smu.getIntegrationTime();
```
For SMUs with only discrete options, the closest over-estimate is chosen.

## Ranges and Limits
SMUs typically allow you to specify what range of values to use for both source and measurement quantities, defining the accuracy to which these values can be set and read. All `SMU` classes provide the following methods to let you do this, either from a source/measure or a voltage/current perspective:
```java
smu.setSourceRange(rangeValue);
smu.setMeasureRange(rangeValue);
smu.useAutoSourceRange();
smu.useAutoMeasureRange();

double  sRange = smu.getSourceRange();
double  mRange = smu.getMeasureRange();
boolean sAuto  = smu.isSourceRangeAuto();
boolean mAuto  = smu.isMeasureRangeAuto();

// === OR ===

smu.setVoltageRange(rangeValue);
smu.setCurrentRange(rangeValue);
smu.useAutoVoltageRange();
smu.useAutoCurrentRange();

double  vRange = smu.getVoltageRange();
double  iRange = smu.getCurrentRange();
boolean vAuto  = smu.isVoltageRangeAuto();
boolean iAuto  = smu.isCurrentRangeAuto();
```
If the SMU in question has only discrete options available for any of these range values then the closest over-estimate will be chosen.

Alternatively, you can configure both voltage and current ranges together like so:
```java
// Set manual ranges
smu.setRanges(voltageRange, currentRange);

// Use auto ranging for both
smu.useAutoRanges();
```

It is important to note that what happens to these settings after changing source mode (ie changing from sourcing `VOLTAGE` to `CURRENT` or vice-versa) is undefined and up to the SMU itself. Therefore, it is recommended that you specify these every time you change mode.

For all of these methods, a range value of `n` means a range of `-n to +n`.

Most of the time you will simply want to use auto-ranging:
```java
smu.setSource(SMU.Source.VOLTAGE);
smu.useAutoRanges();

smu.setSource(SMU.Source.CURRENT);
smu.useAutoRanges();
```

Limits or Compliance values are another important parameter when configuring your SMU. This is the limit on the uncontrolled quantity. That is to say, if you are sourcing voltage then this will be the limit on current, and for sourcing current it will be the limit on voltage. The idea being that you don't want to accidentally fry your device with high currents because you didn't realise the voltage you were applying would drive a huge current.

This can be configured using:
```java
smu.setVoltageLimit(voltageLimit); // Limit voltage when measured
smu.setCurrentLimit(currentLimit); // Limit current when measured
smu.setOutputLimit(limitValue);    // Limit measured quantity

double vLimit = smu.getVoltageLimit();
double iLimit = smu.getCurrentLimit();
double mlimit = smu.getOutputLimit();
```

These settings are stored and linked to the measured quantity. That is to say, you can individually set a voltage and current limit and the SMU will use the relevant one depending on which quantity is being measured.

Like with ranges, you can set the values for both voltage and current simultaneously:
```java
smu.setLimits(voltageLimit, currentLimit);
```

## Terminals Selection
Some SMUs offer terminals on both the front and rear of the instrument. For example, Keithley 2450s have a set of banana plugs on the front and a set of triax connectors on the back. You can select which set of terminals to use by use of the `setTerminals(...)` method like so:
```java
smu.setTerminals(SMU.Terminals.FRONT);
smu.setTerminals(SMU.Terminals.REAR);
```
Note that if you select a set of terminals that does not exist (ie you select `FRONT` on a Keithley 236 which only has rear-facing terminals), then the method call will simply be ignored.

To check which terminals are currently being used:
```java
SMU.Terminals terminals = smu.getTerminals();

switch (terminals) {

    case FRONT:
        System.out.println("Front terminals in use");
        break;

    case REAR:
        System.out.println("Rear terminals in use");
        break;

}
```

You can check both the type of connectors for each set of terminals and whether they actually exist by use of the `getTerminalType(...)` method. For example, to check what terminals are on the front:
```java
SMU.TType type = smu.getTerminalType(SMU.Terminals.FRONT);
```
In the case of a Keithley 2450 this will return:
```java
SMU.TType.BANANA
```
but for a Keithley 236:
```java
SMU.TType.NONE
```
Below is a complete list of `SMU.TType` values:
```java
SMU.TType.TRIAX   // Triaxial connectors
SMU.TType.PHOENIX // Phoenix connectors
SMU.TType.BNC     // BNC/Coaxial connectors
SMU.TType.BANANA  // Banana plug connectors
SMU.TType.NONE    // Terminals do not exist
```
To check which type of terminals are currently in use, you can do something like:
```java
SMU.TType type = smu.getTerminalType(smu.getTerminals());

switch(type) {

    case TRIAX:
        System.out.println("Triaxial connectors in use");
        break;

    case PHOENIX:
        System.out.println("Phoenix connectors in use");
        break;

    case BNC:
        System.out.println("BNC connectors in use");
        break;

    case BANANA:
        System.out.println("Banana connectors in use");
        break;

}
```
## Sweeps
Performing a single-channel sweep with an SMU can be achieved by use of the `do...Sweep(...)` methods. Currently there are three:
```
smu.doLinearSweep(...);
smu.doLogarithmicSweep(...);
smu.doSweep(...);
```
These largely do what they say on the tin. Let's take a look at one of them:
```java
IVPoint[] p = smu.doLinearSweep(
  SMU.Source // Source mode for the sweep (VOLTAGE or CURRENT) 
  double     // Start value for the source 
  double     // End value for the source 
  int        // Number of steps in sweep 
  int        // Time to wait before each measurement (in milliseconds)
  boolean    // Sweep back after sweeping forwards? 
  [onUpdate] // What to do when each measurement is acquired
);
```
This method will perform a linear sweep starting at `min`, taking `nSteps` steps up to `max` waiting for `delayTime` milliseconds before taking a measurement each time. Then if `bothDirections` is set to `true` it will do the same again but backwards from `max` to `min`. Optionally, you can specify something to be run each time a measurement is taken by use of the `onUpdate` argument.

The method returns an array of `IVPoint[]` objects which each contain a voltage-current pair of values. For example, let's do a sweep of voltage from 0 V to 20 V in 10 steps then back again with a 500 ms delay time at each step:
```java
IVPoint[] points = smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true);
```
Each `IVPoint` object has a `voltage` and `current` property:
```java
for (IVPoint point : points) {
  double voltage = point.voltage;
  double current = point.current;
} 
```

Perhaps a simpler way of handling sweep results is to use a `ResultList` object. By passing a two-column `ResultList` as the `onUpdate` parameter, the program will add each data-point as it is recorded to the `ResultList`, with voltage in the first column and current in the second.
```java
ResultList sweepResults = new ResultList("Voltage", "Current");
sweepResults.setUnits("V", "A");

// Do the sweep, putting results in "sweepResults" as they are acquired.
smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true, sweepResults);
```
You can more easily create a `ResultList` suited to a sweep (ie with Voltage and Current columns already configured) by using the `createSweepList()` method:
```java
ResultList sweepResults = smu.createSweepList();
smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true, sweepResults);
```

Alternatively you can provide your own code to be run on each measurement acquisition:
```java
// Number is the measurement number, point is an IVPoint
smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true, (number, point) -> {
    System.out.printf(
        "Measurement number %d: V = %e V, I = %e A\n",
        number, point.voltage, point.current
    );
});
```
Note that anything run from the `onUpdate` parameter will run on a separate thread, thus the sweep will not wait until it has finished before continuing. 

All of this similarly applies to the two other sweep methods:
```java
// Performs a logarithmic sweep
IVPoint[] points = smu.doLogarithmicSweep(
  SMU.Source // Source mode (VOLTAGE/CURRENT),
  double     // Start value for source
  double     // End value for source
  int        // Number of steps
  int        // Delay time in milliseconds
  boolean    // Sweep from start->end then end->start?
  [onUpdate] // What to do on each measurement
);
```
```java
// Performs a sweep using points in the "values" array
IVPoint[] points = smu.doSweep(
  SMU.Source // Source mode
  double[]   // Array of values for source
  int        // Delay time in milliseconds
  boolean    // Sweep back to start afterwards?
  [onUpdate] // What to do after each measurement
);
```
> Pulsed sweeps coming soon

## Multi-Channel SMU Basics
SMUs with multiple channels have a somewhat obvious difference to a regular SMU: they have multiple channels. *SHOCKING*. Because of this, drivers based off the `MCMSU` class (ie multi-channel SMU) allow you to specify which channel you want to perform any of the standard SMU actions defined previously on. For example:
```java
// Set channel 0 to source voltage, channel 1 current
smu.setSource(0, SMU.Source.VOLTAGE);
smu.setSource(1, SMU.Source.CURRENT);

// Set ranges to auto
smu.useAutoVoltageRange(0);
smu.useAutoVoltageRange(1);
smu.useAutoCurrentRange(0);
smu.useAutoCurrentRange(1);

// Set compliance values
smu.setOutputLimit(0, 0.01); // 10 mA
smu.setOutputLimit(1, 10.0); // 10 V

// Set first channel to source 5 V
smu.setBias(0, 5.0);

// Set second channel to source 50 mA
smu.setBias(1, 50e-3);

// Turn on both channels
smu.turnOn(0);
smu.turnOn(1);

// Get the current on the first channel
double current = smu.getCurrent(0);

// Get the voltage on the second channel
double voltage = smu.getVoltage(1);
```
As we can see, you specify which channel by use of a number. These channel numbers start at 0. If you do not specify the channel number, `JISA` will default to the first channel (ie channel 0).

## Sweeps with MCSMUs
You can perform individual sweeps much as before, again specifying the channel number to sweep. However, you can now also perform multi-channel sweeps. Since the configuration of such a sweep is more complex, we end up using `MCSMU.Sweep` objects to first configure the sweep then execute it.

These can come in two forms:
1. Nested Sweeps
2. Combo Sweeps

A nested sweep is when you specify n individual sweeps and they are run in a nested structure. That is to say, for each step in the first sweep, the second sweep is run and so on. A combo sweep is simply a number of sweeps (of equal length) run in unison. To initialise a nested sweep you do the following:
```java
MCSMU.Sweep sweep = smu.createNestedSweep();
```
and to initialise a combo sweep:
```java
MCSMU.Sweep sweep = smu.createComboSweep();
```
Now we can use the `MCSMU.Sweep` object `sweep` to input the parameters of each sweep, much like you would for a normal sweep on a single channel:
```java
sweep.addLinearSweep(
  int        // channel number,
  SMU.Source // source mode [VOLTAGE or CURRENT]
  double     // start value
  double     // end value
  int        // number of steps
  int        // delay (in milli-seconds)
  boolean    // sweep forwards and back again?
);

sweep.addLogarithmicSweep(
  int        // channel number,
  SMU.Source // source mode [VOLTAGE or CURRENT]
  double     // start value
  double     // end value
  int        // number of steps
  int        // delay (in milli-seconds)
  boolean    // sweep forwards and back again?
);

sweep.addSweep(
  int        // channel number,
  SMU.Source // source mode [VOLTAGE or CURRENT]
  double[]   // array of values to use
  int        // delay (in milli-seconds)
  boolean    // sweep forwards and back again?
);
```
When you have configured all the sweeps to run in your multi-channel sweep you can execute it by calling `run()`:
```java
MCIVPoint[] points = sweep.run();
```
Note that the array it returns is now an array of `MCIVPoint` objects instead of `IVPoint` objects. The difference is that each `MCIVPoint` objects contains an `IVPoint` object for each SMU channel. You can get the `IVPoint` object for a given channel by use of `getChannel(...)` like so:
```java
for (MCIVPoint point : points) {

    // Use getChannel(...) to access each channel's data-point:
    IVPoint channel0 = point.getChannel(0);
    IVPoint channel1 = point.getChannel(1);

    // You can extract voltage and current just like before
    double voltage0  = channel0.voltage;
    double current0  = channel0.current;
    double voltage1  = channel1.voltage;
    double current1  = channel1.current;
}
```
You can also just get the voltage and current values in a single line each like so:
```java
for (MCIVPoint point : points) {

    double voltage0  = point.getChannel(0).voltage;
    double current0  = point.getChannel(0).current;
    double voltage1  = point.getChannel(1).voltage;
    double current1  = point.getChannel(1).current;

}
```
Much like with a single-channel sweep you can specify something to happen on each step of the sweep by specifying it as an argument of `run()`:
```java
sweep.run((number, point) - > {
    System.out.printf("Channel 0 I = %e A, Channel 2 V = %e V\n",
        point.getChannel(0).current,
        point.getChannel(2).voltage
    );
});
```
Or you can simply give it a `ResultList` object as before to update with each measurement as it is acquired. Such an object should have a voltage and current column for each channel the SMU has (regardless of how many you are actually using in the sweep). So for a 3-channel SMU:
```java
ResultList results = new ResultList(
    "Voltage 0", "Current 0",
    "Voltage 1", "Current 1",
    "Voltage 2", "Current 2"
);
results.setUnits(
    "V", "A",
    "V", "A",
    "V", "A"
);

sweep.run(results);
```
or
```java
ResultList results = smu.createSweepList();
sweep.run(results);
```

## Treating a Single MCSMU as Separate SMUs
Another way of using the different channels on an `MCSMU` through `JISA` is to treat each channel as its own "virtual" single-channel `SMU`. This is done by use of the `getChannel(...)` method like so:
```java
SMU smu1 = multiSMU.getChannel(0);
SMU smu2 = multiSMU.getChannel(1);
```
So in this case, using `smu1` will actually translate to controlling channel 0 on `multiSMU` and `smu2` the same with channel 1.

The reasoning behind this is that if you had a number of SMUs in your set-up that at some point get replaced by a single multiple-channel SMU, you can swap them out without having to change the bulk of your code. That is, as far as your program is concerned they still are separate instruments.

For example, if we had an experiment that used two Keithley 2450s:
```java
SMU smu1 = new K2450(new GPIBAddress(0,14));
SMU smu2 = new K2450(new GPIBAddress(0,15));

smu1.setVoltage(0.5);
smu2.setCurrent(50e-3);

smu1.turnOn();
smu2.turnOn();

smu1.doLinearSweep(...);
smu2.doLinearSweep(...);

// etc...
```
But then your two SMUs get replaced by a single Keithley 2600, you can simply do this:
```java
MCSMU mcSMU = new K2600B(new GPIBAddress(0,15));
SMU   smu1  = mcSMU.getChannel(0);
SMU   smu2  = mcSMU.getChannel(1);

smu1.setVoltage(0.5);
smu2.setCurrent(50e-3);

smu1.turnOn();
smu2.turnOn();

smu1.doLinearSweep(...);
smu2.doLinearSweep(...);

// etc...
```
That is to say that you only need to change those three lines at the top, the bulk of your code remains the same.

## Treating Multiple SMUs as a Single MCSMU
It is also conceivable that you might want to do the reverse of what we did in the previous section: to treat multiple `SMU` instruments as a single `MCSMU` (ie pretend that n individual SMUs are actually one SMU with n channels). This can be achieved by use of the `SMUCluster` class like so:
```java
SMU   smu1 = new K2450(new GPIBAddress(0,14));
SMU   smu2 = new K236(new GPIBAddress(0,15));
MCSMU smu3 = new K2600B(new GPIBAddress(0,16));

MCSMU combined = new SMUCluster(smu1, smu2, smu3);
```
In the above example we have combined three SMUs into a single virtual SMU called `combined`. K2600B is a multi-channel SMU with two channels. The result is that the `combined` SMU has 4 channels. The first is `smu1`, the second is `smu2` and the third and fourth are the two channels of `smu3`.

This structure is to allow for two things. The first is the reverse of the previous splitting an `MCSMU` into several `SMU` objects: if you have a multi-channel SMU that at some point gets replaced with separate SMUs, you can just use this `SMUCluster` object to carry on as if your separate SMUs are still a single SMU, thus allowing your code to continue working without serious modification. The second is that it allows you to perform multi-channel sweeps using separate SMUs, since `SMUCluster` is derived from `MCSMU`, you can use exactly the same principles as set out in the MCSMU sweep section, ie:
```java
MCMSU.Sweep sweep = combined.createNestedSweep();

sweep.addLinearSweep(0, SMU.Source.VOLTAGE, 0, 20, 10, 500, true);
sweep.addLinearSweep(1, SMU.Source.CURRENT, 0, 50e-3, 5, 750, true);

MCIVPoint[] points = sweep.run();
```

## Example Program: Sweeping a Resistor

This is a very basic program that sweeps current on a resistor, plotting the results in real time.
```java
import JISA.GUI.*;
import JISA.Devices.*;
import JISA.Addresses.*;
import JISA.Experiment.*;
import JISA.*;

public class Main extends GUI {

    public static void run() throws Exception {

        SMU        smu  = new K2450(new GPIBAddress(0, 15));
        ResultList list = smu.createSweepList();

        Table table = new Table("Table of Results", list);
        Plot  plot  = new Plot("Plot of Results", list);
        Grid  grid  = new Grid("Results", table, plot);

        grid.show();

        smu.doLinearSweep(
                SMU.Source.CURRENT,    // Sweep current
                0,                     // Start current
                50e-3,                 // End current
                10,                    // No. steps each way
                500,                   // Delay time, ms
                true,                  // Sweep forwards then back again
                list                   // Put results in list
        );

        smu.turnOff();                 // Turn off when done

        list.output("results.csv");    // Output results to CSV file

    }

    public static void main(String[] args) {
        try {
            run();
        } catch (Exception e) {
            Util.exceptionHandler(e);
        }
    }

}
```
This results in the following:

![](https://i.imgur.com/JWsMGw3.png)

and `results.csv`:
```csv
Voltage [V],Current [A]
0.000000e+00,0.000000e+00
3.256305e-01,5.555556e-03
6.161951e-01,1.111111e-02
9.170530e-01,1.666667e-02
1.262041e+00,2.222222e-02
1.609373e+00,2.777778e-02
1.859845e+00,3.333333e-02
2.264821e+00,3.888889e-02
2.436733e+00,4.444444e-02
2.727225e+00,5.000000e-02
2.572243e+00,4.444444e-02
2.144796e+00,3.888889e-02
1.981046e+00,3.333333e-02
1.658071e+00,2.777778e-02
1.259545e+00,2.222222e-02
9.747296e-01,1.666667e-02
6.511244e-01,1.111111e-02
3.274936e-01,5.555556e-03
```
## Example in Python
```python
import sys
sys.path.append("/path/to/JISA.jar")
from JISA.GUI        import GUI, Table, Plot, Grid
from JISA.Addresses  import GPIBAddress
from JISA.Devices    import SMU, K2450
from JISA.Experiment import ResultList


def run():
    
    GUI.startGUI()
    
    smu = K2450(GPIBAddress(0, 15))
    lst = smu.createSweepList()
    
    table = Table("Table of Results", lst)
    plot  = Plot("Plot of Results", lst)
    grid  = Grid("Results", [table, plot])
    
    grid.show()
    
    smu.doLinearSweep(SMU.Source.CURRENT, 0, 50e-3, 10, 500, True, lst)
    
    smu.turnOff()
    
    lst.output("results.csv")

try:
    run()
except:
    print("There was an exception");
```