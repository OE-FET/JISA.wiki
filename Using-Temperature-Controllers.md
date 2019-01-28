# Using Temperature Controllers
This page is intended to give you an overview of how to use devices that extend the `TController` class or one of its derivatives.

## Basic Principles
By and large, temperature controllers all have a very similar set of features. Essentially, they are PID controllers that allow you to specify a set-point. However, some controllers have multiple temperature sensors and some have multiple control outputs. For this reason there are three different abstract classes for temperature controllers in `JISA`:
* `TController` - Standard single-channel temperature controller
* `MSTController` - Multiple sensor temperature controller
* `MSMOTController` Multiple sensor, multiple output temperature controller

The difference between these largely comes down to giving you the ability to specify which channel a command should apply to (much like with `MCSMU` vs `SMU`).

In general, however, all `TControllers` should provide you with the means to:
* Acquire temperature measurements
* Set the target temperature (set point)
* Manually or automatically control heater and/or gas flow
* Set and query P, I and D values
* Enable/disable automatic PID values (using lookup table)
* Wait for stable temperatures

## Basic Control
The most central feature of a temperature controller is its ability to... control temperature. To this end, things are quite simple. Let's assume we have an ITC503 that has been fully tuned/calibrated for our set-up and we want it to cool down to 150 K:
```java
// Connect to instrument
ITC503 controller = new ITC503(new GPIBAddress(0,20));

// Auto heater, auto PID and set target
controller.useAutoHeater();
controller.useAutoPID(true);
controller.setTargetTemperature(150.0);

double currentTemperature = controller.getTemperature();
double setTemperature     = controller.getTargetTemperature();
```
The controller is now set to achieve a temperature of 150 K, automatically controlling the heater output to achieve this and using its internal lookup-table of PID values.

If we want the program to wait at this point until we've reached our target temperature we can use:
```java
// Stable at set-point within 1% for 10 seconds
controller.waitForStableTemperature();
// Stable at 150 K within 1% for 10 seconds
controller.waitForStableTemperature(150.0);
// Stable at 150 K within 0.5% for 5 seconds
controller.waitForStableTemperature(150.0, 0.5, 50000); 
```
or we could have set the target and waited in one line:
```java
controller.setTargetAndWait(150.0);
```
If our controller has multiple temperature sensors (the ITC503 has 3) you can specify which sensor to use for control by specifying its number (counting up, starting at 0):
```java
controller.useSensor(2); // Use third sensor
```
and the same for querying the current temperature value:
```java
double currentTemperature = controller.getTemperature(sensorNumber);
```
If no sensor number is specified the default sensor will be used (by default this is sensor 0, but can be changed by used of `setDefaultSensor(...)`).

In the case of a `MSMOTController` (such as the LakeShore 336) you can specify which output channel these settings are to apply to by specifying the channel number (starts with 0, so 2 output channels would be: 0, 1):
```java
LS336 controller = new LS336(new GPIBAddress(0,25));

// Use third sensor (sensor 2) with second output (output 1)
controller.useSensor(1, 2) 
controller.useAutoHeater(1);
controller.useAutoPID(1,true);
controller.setTargetTemperature(1, 150.0);
controller.waitForStableTemperature();
```
In the above example we have applied the same settings but specifically for the second heater output of a LakeShore 336 (ie output channel 1 is the second output because the first is channel 0)

If no output number is specified the default output will be used (by default this is output 0, but can be changed by used of `setDefaultOutput(...)`).

## Heater and Gas Flow
Temperature controllers typically control heater(s) and gas/cryogen flow to achieve temperature control (ie by balancing heating and cooling power). To query and control these aspects directly you can make use of the following methods:
```java
// Set heater output to 10% of maximum
controller.setManualHeater(10.0); 
// Set gas flow to 25.0 units
controller.setManualFlow(25.0)

// Switch back to automatic control instead
controller.useAutoHeater();
controller.useAutoFlow();

// Query values
double flow = controller.getGasFlow();
double heat = controller.getHeaterPower();

// Check whether they are currently automatic or not
boolean isAutoHeat = controller.isHeaterAuto();
boolean isAutoFlow = controller.isFlowAuto();
```
Heater power is specified as a percentage of the maximum value and gas flow is in arbitrary units, defined by the controller itself. If your temperature controller does not have the ability to control gas flow the "set" gas flow methods will throw a `DeviceException` and "get" methods will return `0` or `false`.

Many controllers offer the ability to change the maximum power output of the heater, often as a series of logarithmic options (eg "High, Med and Low" for LS336). `JISA` allows you to do this by use of the `setHeaterRange(...)` method which sets the maximum allowed heater output power as a percentage of the absolute maximum. For systems with only discrete options (such as the LS336), this will select the closest over-estimate:
```java
controller.setHeaterRange(10.0); // Set to 10% of absolute max
```
This range can be queried by use of `getHeaterRange()`:
```java
double rangePCT = controller.getHeaterRange();
```

For multi-output controllers:
```java
// Set manual values
// Set heater output to 10% of maximum
controller.setManualHeater(output, 10.0);
// Set gas flow to 25.0 units
controller.setManualFlow(output, 25.0);

// Switch back to automatic control instead
controller.useAutoHeater(output);
controller.useAutoFlow(output);

// Query values
double flow = controller.getGasFlow(output);
double heat = controller.getHeaterPower(output);

// Check whether they are currently automatic or not
boolean isAutoHeat = controller.isHeaterAuto(output);
boolean isAutoFlow = controller.isFlowAuto(output);

// Heater range
controller.setHeaterRange(output, pct);
double range = controller.getHeaterRange(output);
```

## PID Settings
Controlling the PID values for the controller is easy. To set them manually and to query them simple use:
```java
controller.setPValue(newPValue);
controller.setIValue(newIValue);
controller.setDValue(newDValue);

double P = controller.getPValue();
double I = controller.getIValue();
double D = controller.getDValue();
```
With a multi-output controller, as before, you just add the output channel number to the call:
```java
controller.setPValue(output, newPValue);
controller.setIValue(output, newIValue);
controller.setDValue(output, newDValue);

double P = controller.getPValue(output);
double I = controller.getIValue(output);
double D = controller.getDValue(output);
```
Further to simply setting individual PID values, you can also specify PID "zones". This is when the controller uses a look-up table to automatically adjust the PID values for different temperature ranges. Before using this, you must configure the zones. Each zone is defined by use of a `PIDZone` object. These are constructed like so:
```java
PIDZone zone = new PIDZone(minT, maxT, P, I, D, heaterRange);
```
Where `minT` and `maxT` define the temperature range this zone applies to, `P`, `I` and `D` are the PID values to use for that range and `heaterRange` is the maximum heater range allowed (percentage of absolute max, see previous section).

The configuration is done by giving a series of these objects to the `setAutoPIDZones(...)` method, for example:
```java
controller.setAutoPIDZones(
    new PIDZone(  0, 150, 20, 10, 0, 100), //   0 K -> 150 K : P=20 I=10 D=0 R=100%
    new PIDZone(150, 250, 10, 25, 3, 10),  // 150 K -> 250 K : P=10 I=25 D=3 R=10%
    new PIDZone(250, 500,  5,  5, 5, 1)    // 250 K -> 500 K : P=5  I=5  D=5 R=1%
);
```
Alternatively, if you wish to define a zone where heater power is set manually (for example a temperature range you only ever go through to warm up), you can simply specify the percentage heater power instead of PID values like so:
```java
PIDZone zone = new PIDZone(minT, maxT, heaterPower, heaterRange);
```
Therefore, in-line, this looks like:
```java
controller.setAutoPIDZones(
    new PIDZone(0, 150, 100, 100),        //   0 K -> 150 K : 100% Heater, 100% Range
    new PIDZone(150, 250, 10, 25, 3, 10), // 150 K -> 250 K : P=10 I=25 D=3 R=10%
    new PIDZone(250, 500,  5,  5, 5,  1)  // 250 K -> 500 K : P=5  I=5  D=5 R=1%
);
```
Then, when the zones are set, you can enable (and disable) auto PID control using `useAutoPID(...)` like so:
```java
controller.useAutoPID(true);
// == or to disable ==
controller.useAutoPID(false);
```
For multi-output controllers:
```java
controller.setAutoPIDZones(
    output,
    new PIDZone(...),
    new PIDZone(...),
    ...
);
controller.useAutoPID(output, true/false);
```
By default, this auto PID control is implemented at the software level. In such cases, the computer will poll the controller for temperature every 1 second and decide whether to adjust the PID values. In some cases, this feature may be part of the controller itself (such as with the LakeShore 336 controller). In cases like these `JISA` will endeavour to use the feature on the instrument itself if it can. However, there may be restrictions that apply like on the LS336 you can only have a maximum of 10 zones (whereas in software you can have as many as RAM will allow). Therefore `JISA` may switch back to the default software implementation in some cases (ie more than 10 zones for LS336).

## Being Clever with Multiple Outputs
Much like with an `MCSMU`, a temperature controller with multiple outputs (or if you like, multiple control loops) can be split into individual "virtual" objects. For example, let's say we have an LS336 with output 0 controlling a cryostat base and output 1 controlling the corresponding sample stage temperature. Then by use of `getOutput(...)`:
```java
LS336 tc = new LS336(new SerialAddress(4));

TController base  = tc.getOutput(0);
TController stage = tc.getOutput(1);
```
This now helps make our code more readable as now you can control each PID-loop using `base` and `stage`. For instance, to check their temperatures:
```java
double baseTemperature  = base.getTemperature();
double stageTemperature = stage.getTemperature();
```
Now, let's say we wanted the sample stage to be at 150 K, and the base to be as low as possible to act as a heat-sink:
```java
// Make the base as cold as possible
base.setTargetTemperature(0);
base.setManualHeater(0);

// We want the sample stage to be 150 K
stage.setTargetTemperature(150);
stage.useAutoHeater();

stage.setAutoPIDZones(
    new PIDZone(  0, 150, 20, 10, 0, 100),
    new PIDZone(150, 300, 10,  5, 0, 100),
    new PIDZone(300, 500,  5,  5, 5, 100)
);

stage.useAutoPID(true);
```