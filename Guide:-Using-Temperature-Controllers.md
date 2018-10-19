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

## Temperature Control
The most central feature of a temperature controller is its ability to... control temperature. To this end, things are quite simple. Let's assume we have an ITC503 that has been fully tuned/calibrated for our set-up and we want it to cool down to 150 K:
```java
// Connect to instrument
ITC503 controller = new ITC503(new GPIBAddress(0,20));

// Auto heater, auto PID and set target
controller.useAutoHeater();
controller.useAutoPID();
controller.setTargetTemperature(150.0);
```
The controller is now set to achieve a temperature of 150 K, automatically controlling the heater output to achieve this and using its internal lookup-table of PID values.

If we want the program to wait at this point until we've reached our target temperature we can use:
```java
controller.waitForStableTemperature(150.0);
```
or we could have set the target and waited in one line:
```java
controller.setTargetAndWait(150.0);
```
If our controller has multiple temperature sensors (the ITC503 has 3) you can specify which sensor to use for control by specifying its number (counting up, starting at 0):
```java
controller.useSensor(2); // Use third sensor
```

In the case of a `MSMOTController` (such as the LakeShore 336) you can specify which output channel these settings are to apply to by specifying the channel number (starts with 0, so 2 output channels would be: 0, 1):
```java
LS336 controller = new LS336(new GPIBAddress(0,25));

controller.useSensor(1, 2) // Use third sensor (sensor 2) with second output (output 1)
controller.useAutoHeater(1);
controller.useAutoPID(1);
controller.setTargetTemperature(1, 150.0);
```
In the above example we have applied the same settings but specifically for the second heater output of a LakeShore 336 (ie output channel 1 is the second output because the first is channel 0)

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