# Source Measure Units
```Java
public abstract class SMU extends VISADevice
```
Abstract class to define the standard functionality of source measure units.
***
Abstract class
This page is created from the JavaDoc of the `SMU` abstract class, detailing all the standard `SMU` methods, what they do (or should do if you are implementing an `SMU`-derived class).

In plain English, this page details all the methods that you can use on any Source Measure Unit object, regardless of make and model.

## Abstract Methods
These methods must be implemented in all classes extending `SMU`.
***
### Get Voltage
```Java
public abstract double getVoltage() throws DeviceException, IOException
```

Returns the voltage either being applied or measured by the SMU.

 * **Returns:** Voltage value

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Get Current
```Java
public abstract double getCurrent() throws DeviceException, IOException
```

Returns the current either being injected or measured by the SMU.

 * **Returns:** Current value

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Set Voltage
```Java
public abstract void setVoltage(double voltage) throws DeviceException, IOException
```

Sets the voltage value to be applied by the SMU (switching to voltage source mode if not already)

 * **Parameters:** `voltage` — Value to set

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Set Current
```Java
public abstract void setCurrent(double current) throws DeviceException, IOException
```

Sets the current value to be applied by the SMU (switching to current source mode if not already)

 * **Parameters:** `current` — Value to set

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Turn On
```Java
public abstract void turnOn() throws DeviceException, IOException
```

Turns the output of the SMU on

 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Turn Off
```Java
public abstract void turnOff() throws DeviceException, IOException
```

Turns the output of the SMU off

 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Is On
```Java
public abstract boolean isOn() throws DeviceException, IOException
```

Checks whether the output of the SMU is currently enabled

 * **Returns:** Is the output on?

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Set Source
```Java
public abstract void setSource(Source source) throws DeviceException, IOException
```

Sets the source mode of the SMU (VOLTAGE or CURRENT)

 * **Parameters:** `source` — Source mode to set

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Get Source
```Java
public abstract Source getSource() throws DeviceException, IOException
```

Returns the current source mode of the SMU (VOLTAGE OR CURRENT)

 * **Returns:** Source mode

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Set Bias
```Java
public abstract void setBias(double level) throws DeviceException, IOException
```

Sets the value for whichever parameter is currently being sourced

 * **Parameters:** `level` — The level to set

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Get Source Value
```Java
public abstract double getSourceValue() throws DeviceException, IOException
```

Returns the value of whichever parameter is set as source currently

 * **Returns:** Value of source

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Get Measure Value
```Java
public abstract double getMeasureValue() throws DeviceException, IOException
```

Returns the value of whichever parameter is set as measure currently

 * **Returns:** Value of measure

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
## Concrete Methods
These are methods that have an implementation provided in `SMU`, thus you do not need to provide your own implementation when extending `SMU`. However, you may wish to if the SMU you are writing for has a specific means of performing these tasks that would be more efficient than the manual approach taken by these methods.
***
### Perform Linear Sweep
```Java
public DataPoint[] performLinearSweep(Source source, double min, double max, int numSteps, long delay) throws DeviceException, IOException
```

Performs a linear sweep of either VOLTAGE or CURRENT, returning the V-I data points as an array of DataPoint objects

 * **Parameters:**
   * `source` — VOLTAGE or CURRENT
   * `min` — Minimum source value
   * `max` — Maximum source value
   * `numSteps` — Number of steps in sweep
   * `delay` — Amount of time, in milliseconds, to wait before taking each measurement

     <p>
 * **Returns:** Array of DataPoint objects containing I-V data points

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error

```Java
public DataPoint[] performLinearSweep(Source source, double min, double max, int numSteps, long delay, ProgressMonitor onUpdate) throws DeviceException, IOException
```

Performs a linear sweep of either VOLTAGE or CURRENT, returning the V-I data points as an array of DataPoint objects whilst allowing you to keep track of the sweep's progress via a ProgressMonitor object.

 * **Parameters:**
   * `source` — VOLTAGE or CURRENT
   * `min` — Minimum source value
   * `max` — Maximum source value
   * `numSteps` — Number of steps in sweep
   * `delay` — Amount of time, in milliseconds, to wait before taking each measurement
   * `onUpdate` — Method to run each time a new measurement is completed

     <p>
 * **Returns:** Array of DataPoint objects containing I-V data points

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Perform Logarithmic Sweep
```Java
public DataPoint[] performLogarithmicSweep(Source source, double min, double max, int numSteps, long delay) throws DeviceException, IOException
```

Performs a logarithmic sweep of either VOLTAGE or CURRENT, returning V-I data points as an array of DataPoint objects.

 * **Parameters:**
   * `source` — VOLTAGE or CURRENT
   * `min` — Minimum source value
   * `max` — Maximum source value
   * `numSteps` — Number of steps in sweep
   * `delay` — Amount of time, in milliseconds, to wait before taking each measurement

     <p>
 * **Returns:** Array of DataPoint objects containing V-I data points

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error

```Java
public DataPoint[] performLogarithmicSweep(Source source, double min, double max, int numSteps, long delay, ProgressMonitor onUpdate) throws DeviceException, IOException
```

Performs a logarithmic sweep of either VOLTAGE or CURRENT, returning V-I data points as an array of DataPoint objects whilst allowing you to keep track of the sweep's progress via a ProgressMonitor object.

 * **Parameters:**
   * `source` — VOLTAGE or CURRENT
   * `min` — Minimum source value
   * `max` — Maximum source value
   * `numSteps` — Number of steps in sweep
   * `delay` — Amount of time, in milliseconds, to wait before taking each measurement
   * `onUpdate` — Method ot run each time a new measurement is completed

     <p>
 * **Returns:** Array of DataPoint objects containing V-I data points

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
### Perform Sweep
```Java
public DataPoint[] performSweep(Source source, double[] values, long delay, ProgressMonitor onUpdate) throws DeviceException, IOException
```

Performs a logarithmic sweep of either VOLTAGE or CURRENT, returning V-I data points as an array of DataPoint objects whilst allowing you to keep track of the sweep's progress via a ProgressMonitor object.

 * **Parameters:**
   * `source` — VOLTAGE or CURRENT
   * `values` — Array of values to use in the sweep
   * `delay` — Amount of time, in milliseconds, to wait before taking each measurement
   * `onUpdate` — Method ot run each time a new measurement is completed

     <p>
 * **Returns:** Array of DataPoint objects containing V-I data points

     <p>
 * **Exceptions:**
   * `DeviceException` — Upon incompatibility with device
   * `IOException` — Upon communications error
***
## Enumerations and Sub-Classes
These are structures provided by the `SMU` class used in the standard operation of an SMU. You do not need to implement these yourself as `SMU` provides their implementations.
***
### Source
```Java
public enum Source
```
An enumeration of the different sourcing modes for an SMU.

* `VOLTAGE` - The SMU will source voltage
* `CURRENT` - The SMU will source current

***
### DataPoint
```Java
public class DataPoint
```
Class to contain voltage-current data points

* **Parameters:**
   * `voltage` — A double containing the voltage value in the data-point
   * `current` — A double containing the current value in the data-point

***
### ProgressMonitor
```Java
public interface ProgressMonitor
```

Structure for defining what to do on each update