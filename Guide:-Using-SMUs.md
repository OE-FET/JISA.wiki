# Using SMUs
This is a guide to using the standard implementation of SMUs within JISA, including Multi-Channel SMUs. Specifically, we shall cover:
* Operating Principles
* Sweeps
* Multi-Channel SMU Basics
* Treating a Single MCSMU as Separate SMUs
* Treating Multiple SMUs as a Single MCSMU
* Multi-Channel Sweeps

## Operating Principles
Whilst each model of SMU will have its own way of operating at a hardware level, the JISA library aims to provide a common interface for all devices. As such, all SMUs when controlled through JISA have the same operating principles, be they reflected in the hardware or simulated at the software level.

These principles are fairly straight-forward. The first is the nature of configuring the SMUs output. Let's examine this with the help of an example:
```Java
SMU smu = new K236(new GPIBAddress(0,16));
smu.turnOff();
smu.setVoltage(5.0);
smu.setCurrent(50e-3);
```
The first thing we do after connecting to the SMU is make sure it is "turned off" by using `turnOff()`, ignore this for now. We then tell it to source 5 V but then tell it to source 50 mA. The end result is that it will source 50 mA. Using `setVoltage(...)` or `setCurrent(...)` will switch its sourcing mode to the relevant quantity. In effect `setCurrent(50e-3)` caused our SMU to disregard the previous `setVoltage(5.0)`. This is how the output of the SMU is configured.

The second thing to realise is that the SMU will not output/source anything until it has been "turned on". This is why we began by making sure the SMU was "turned off" so that our settings were not immediately applied. This the full code to source 50 mA would be:
```Java
SMU smu = new K236(new GPIBAddress(0,16));
smu.turnOff();
smu.setCurrent(50e-3);
smu.turnOn();
```
This is despite the fact the a Keithley 236 SMU would ordinarily output immedately. For this model of SMU this functionality is being simulated by software which makes sure the SMU itself is configured to output 0 until it is switched on at which point the configuration stored in the program is written to the device to make it output. Conversely, a Keithley 2450 has an in-built on/off switch for its output and actually behaves this way on the hardware level.

So important to points to remember:
* Setting voltage or current will cause it to switch to that source mode and disregard any previous `setVoltage`/`setCurrent` calls
* Nothing will be output until the SMU has been put in an "on" state, regardless of whether the SMU in question actually has this ability in hardware.

Measuring either voltage or current is performed using the `getVoltage()` and `getCurrent` methods like so:
```Java
double voltage = smu.getVoltage();
double current = smu.getCurrent();
```
This is regardless of whichever source-mode the SMU is currently in. If you are sourcing voltage, then `getCurrent()` will return the measured current value and `getVoltage()` will return the applied voltage value.

Alternatively you can use the "sourced" and "measured" quantities instead of "voltage" and "current":
```Java
// Set to voltage source mode
smu.setSource(SMU.Source.VOLTAGE);     

// Set sourced quantity to 5.0 (ie 5 V in this case, 5 A if it were current) 
smu.setBias(5.0);

// Returns the value of the quantity being sourced
double voltage = smu.getSourceValue();

// Returns the value of the quantity being measured
double current = smu.getMeasureValue();
```
## Sweeps
Performing a single-channel sweep with an SMU can be achieved by use of the `do...Sweep(...)` methods. Currently there are three:
```
smu.doLinearSweep(...);
smu.doLogarithmicSweep(...);
smu.doSweep(...);
```
These largely do what they say on the tin. Let's take a look at one of them:
```Java
IVPoint[] p = smu.doLinearSweep(
  SMU.Source source, 
  double     min, 
  double     max, 
  int        nSteps, 
  int        delayTime, 
  boolean    bothDirections, 
  [onUpdate]
);
```
This method will perform a linear sweep starting at `min`, taking `nSteps` steps up to `max` waiting for `delayTime` milliseconds before taking a measurement each time. Then if `bothDirections` is set to `true` it will do the same again but backwards from `max` to `min`. Optionally, you can specify something to be run each time a measurement is taken by use of the `onUpdate` argument.

The method returns an array of `SMU.DataPoint[]` objects which each contain a voltage-current pair of values. For example, let's do a sweep of voltage from 0 V to 20 V in 10 steps then back again with a 500 ms delay time at each step:
```Java
IVPoint[] points = smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true);
```
Each `IVPoint` object has a `voltage` and `current` property:
```Java
for (IVPoint point : points) {
  double voltage = point.voltage;
  double current = point.current;
} 
```

Perhaps a simpler way of handling sweep results is to use a `ResultList` object. By passing a two-column `ResultList` as the `onUpdate` parameter, the program will add each data-point as it is recorded to the `ResultList`, with voltage in the first column and current in the second.
```Java
ResultList sweepResults = new ResultList("Voltage", "Current");
sweepResults.setUnits("V", "A");

// Do the sweep, putting results in "sweepResults" as they are acquired.
smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true, sweepResults);
```

Alternatively you can provide your own code to be run on each measurement acquisition:
```Java
// Number is the measurement number, point is an IVPoint
smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 20, 10, 500, true, (number, point) -> {
    System.out.printf(
        "Measurement number %d: V = %e V, I = %e A\n",
        number, point.voltage, point.current
    );
});
```

All of this similarly applies to the two other sweep methods:
```Java
// Performs a logarithmic sweep
IVPoint[] points = smu.doLogarithmicSweep(
  SMU.Source sourceType,
  double     startValue,
  double     endValue,
  int        numberOfSteps,
  int        delayTime,
  boolean    forwardsAndBackwards?,
  [onUpdate]
);
```
```Java
// Performs a sweep using points in the "values" array
IVPoint[] points = smu.doSweep(
  SMU.Source sourceType,
  double[]   values
  int        delayTime,
  boolean    forwardsAndBackwards?,
  [onUpdate]
);
```

## Multi-Channel SMU Basics
SMUs with multiple channels have a somewhat obvious difference to a regular SMU: they have multiple channels. *SHOCKING*. Because of this, drivers based off the `MCMSU` class (ie multi-channel SMU) allow you to specify which channel you want to perform any of the standard SMU actions defined previously on. For example:
```Java
// Set first channel to source 5 V
smu.setVoltage(0, 5.0);

// Set second channel to source 50 mA
smu.setCurrent(1, 50e-3);

// Turn on both channels
smu.turnOn(0);
smu.turnOn(1);

// Get the current on the first channel
double current = smu.getCurrent(0);

// Get the voltage on the second channel
double voltage = smu.getVoltage(1);
```
As we can see, you specify which channel by use of a number. These channel numbers start at 0. If you do not specify the channel number, `JISA` will default to the first channel (ie channel 0).

## Treating a Single MCSMU as Separate SMUs
Another way of using the different channels on an `MCSMU` through `JISA` is to treat each channel as its own "virtual" single-channel `SMU`. This is done by use of the `getChannel(...)` method like so:
```Java
SMU smu1 = multiSMU.getChannel(0);
SMU smu2 = multiSMU.getChannel(1);
```
So in this case, using `smu1` will actually translate to controlling channel 0 on `multiSMU` and `smu2` the same with channel 1.

The reasoning behind this is that if you had a number of SMUs in your set-up that at some point get replaced by a single multiple-channel SMU, you can swap them out without having to change the bulk of your code. That is, as far as your program is concerned they still are separate instruments.

For example, if we had an experiment that used two Keithley 2450s:
```Java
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
```Java
MCSMU mcSMU = new K2600(new GPIBAddress(0,15));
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

