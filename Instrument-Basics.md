# Instrument Basics
This page exists to show you how to connect to an instrument and give you an idea of how you might then use that connection to control the instrument.

Connecting to an instrument in `JISA` is as simple as instantiating the relevant object. For example, the using the `K2450` class for a Keithley 2450 SMU connected to GPIB 15:

**Java**
```java
K2450 smu = new K2450(new GPIBAddress(0,15));
```
**Python**
```python
smu = K2450(GPIBAddress(0,15));
```
You can then use this `smu` object to control the instrument like so:
```java
smu.setVoltage(5.0);
smu.useAutoRanges();
smu.setIntegrationTime(0.2);
smu.turnOn();
```
### Contents
1. [Drivers](#drivers)
2. [Connecting to Instruments](#connecting-to-instruments)
3. [Basic Control Example](#basic-control-example)
4. [Searching for Instruments](#searching-for-instruments)
5. [The `VISA` and `VISADevice` classes](#visa-and-visadevice-classes)
6. [Abstract Classes](#abstract-classes)
7. [Why Java?](#yes-but-will-why-didnt-you-write-it-in-python)

## Drivers
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

As mentioned in the [Getting Started](./Getting-Started) guide, there are several different drivers `JISA` will try to use. These are:
* VISA
* Linux-GPIB
* NI-GPIB
* Serial (COM)

If `JISA` cannot load at least one of these, your program will terminate with an error when the instrument control part of `JISA` is first initialised. When this happens you will see terminal output like the following:
```
Attempting to load drivers.
Trying VISA driver...                	Success.
Trying Linux GPIB (libgpib) driver...	Nope.
Trying NI-GPIB (ni4882) driver...    	Success.
Trying Serial driver...              	Success.
Successfully loaded 3 drivers.
```
This will tell you which drivers are working and which are not. Typically the final one "Serial" should always work at least. In the above example, which was from a Windows set-up, all but Linux-GPIB were successfully loaded.

When connecting to an instrument, `JISA` will attempt to connect using each of these drivers in the order they are listed here. So in the case of the system that gave the above output it will try VISA first, failing that it will try NI-GPIB and failing that it will try direct COM port access.

## Connecting to Instruments
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

The most basic thing to do, and probably first thing you will do, is to establish communications with an instrument. Before doing this, you need to know how your instrument is connected to your computer and any relevant address that might go with that.

For instance your device might be connected via:
* GPIB
* USB
* Ethernet TCP-IP
* Serial Port / RS232

To specify the protocol and address, `JISA` provides a selection of `Address` objects. If you know the VISA resource-name (ie the VISA address) of the instrument then you can enter it directly by use of `StrAddress`. For example:
```java
new StrAddress("GPIB0::15::INSTR");
```
However, `JISA` also implements more specialised `Address` classes to allow you to more easily specify instrument addresses, including:
```java
// GPIB
new GPIBAddress(int boardNumber, int addressNumber);

// Serial
new SerialAddress(int portNumber);

// TCPIP (VXI-11)
new TCPIPAddress(String hostAddress);

// USB
new USBAddress(int vendorID, int productID, String serialNumber);
```

So we could write our `"GPIB0::15:INSTR"` address instead using:
```java
new GPIBAddress(0, 15);
```
or if it were connected via TCP-IP instead with IP address `192.168.0.5` then I would write:
```java
new TCPIPAddress("192.168.0.5");
```

Connecting to an instrument is then done by instantiating the relevant class. For example, if I wanted to connect to a Keithley 2450, then I will want to use the `K2450` class/driver. When doing this, you need to provide the address. So for our example where it was connected via GPIB, we would write:
```java
K2450 smu = new K2450(new GPIBAddress(0, 15));
```
Provided nothing goes wrong here, your connection is now established and the object `smu` is ready to be used to control your SMU.

Some more examples:
```java
// ITC-503 t-controller on GPIB address 20
ITC503 itc503 = new ITC503(new GPIBAddress(0, 20));

// SR830 lock-in on serial port 5
SR830 sr830 = new SR830(new SerialAddress(5));

// Keithley 2600B series at IP address 192.168.0.2
K2600B k2600b = new K2600B(new TCPIPAddress("192.168.0.2"));

// Keithley 2450 with serial number 57463 connected via USB
K2450 k2450 = new K2450(new USBAddress(0x05E6, 0x2450, "57463"));
```
The same examples, but in Python (where there is no strong variable typing and the `new` keyword isn't used to instantiate objects):
```python
# ITC-503 t-controller on GPIB address 20
itc503 = ITC503(GPIBAddress(0, 20));

# SR830 lock-in on serial port 5
sr830 = SR830(SerialAddress(5));

# Keithley 2600B series at IP address 192.168.0.2
k2600b = K2600B(TCPIPAddress("192.168.0.2"));

# Keithley 2450 with serial number 57463 connected via USB
k2450 = K2450(USBAddress(0x05E6, 0x2450, "57463"));
```
These objects now "represent" your instrument in the program. Calling their methods will cause commands to be sent to the instrument and/or data to be read from it. For example we can tell the ITC-503 to change its set-point to 100 K, then tell it to use automatica heater control, then take a temperature reading and output it to the terminal like so:

**Java**
```java
itc503.setTargetTemperature(100.0);
itc503.useAutoHeater();

double temp = itc503.getTemperature();
System.out.printf("Temperature is %e K\n", temp);
```
**Python**
```python
itc503.setTargetTemperature(100.0);
itc503.useAutoHeater();

temp = itc503.getTemperature();
print("Temperature is %e K" % temp);
```

## Basic Control Example
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

The following is an example of something you might do using your newly instantiated K2450 object:

**Java**
```java
// Connect to the SMU, storing it in "smu"
K2450 smu = new K2450(new GPIBAddress(0, 15));

// Make array of numbers ranging from 0 to 60, in 61 steps
double[] voltages = Util.makeLinearArray(0, 60, 61);

// Set to source 0 volts and turn on output
smu.setVoltage(0.0);
smu.turnOn();

// Loop over voltage values
for (double v : voltages) {

    // Tell SMU to source this voltage
    smu.setVoltage(v);
    
    // Wait 0.5 seconds (500 ms)
    Util.sleep(500);
    
    // Take a voltage then a current reading
    double voltage = smu.getVoltage();
    double current = smu.getCurrent();
    
    double power      = voltage * current;
    double resistance = voltage / current;

    //...do something with values...
}

// Turn off output now that we're done
smu.turnOff();
```
**Python**
```python
# Connect to the SMU, storing it in "smu"
smu = K2450(GPIBAddress(0, 15));

# Make array of numbers ranging from 0 to 60, in 61 steps
voltages = Util.makeLinearArray(0, 60, 61);

# Set to source 0 volts and turn on output
smu.setVoltage(0.0);
smu.turnOn();

# Loop over voltage values
for v in voltages:

    # Tell SMU to source this voltage
    smu.setVoltage(v);
    
    # Wait 0.5 seconds (500 ms)
    Util.sleep(500);
    
    # Take a voltage then a current reading
    voltage = smu.getVoltage();
    current = smu.getCurrent();
    
    power      = voltage * current;
    resistance = voltage / current;

    #...do something with values...

# Turn off output now that we're done
smu.turnOff();
```

## Searching for Instruments
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

If you are unsure on the address of your device you can ask `JISA` to supply you with an array of the addresses of all connected instruments that it can detect. This is done by use of `VISA.getInstruments()` like so:

**Java**
```java
Address[] addresses = VISA.getInstruments();
```
**Python**
```python
addresses = VISA.getInstruments();
```

You can then loop through this array and output the raw VISA address as a string using `.toString()` like this:

**Java**
```java
for (Address address : addresses) {
    System.out.println(address.toString());
}
```
**Python**
```python
for address in addresses:
    print(address.toString());
```

This will output something like:
```
ASRL0::INSTR
GPIB0::15::INSTR
GPIB0::30::INSTR
ASRL5::INSTR
```

You can then either work out from the raw VISA address which Address object and parameters you should use, or just copy and paste it into a `StrAddress` object:
```java
K2450 smu = new K2450(new StrAddress("GPIB0::15::INSTR"));
// === OR ===
K2450 smu = new K2450(new GPIBAddress(0, 15));
```
```python
smu = K2450(StrAddress("GPIB0::15::INSTR"));
// === OR ===
smu = K2450(GPIBAddress(0, 15));
```

Alternatively, if you wish to use a GUI, you can call the `GUI.browseVISA()` method (more info in [Dialogues](./Dialogues#visa-instrument-browser)) to open a VISA Instrument selection dialogue. This will return the `Address` object representing the selected instrument, or `null` (`None` in Python) if cancelled.

**Java**
```java
Address address = GUI.browseVISA();

// Need to check that it isn't "null"
System.out.printf(
    "You chose: %s\n", 
    address == null ? "Nothing" : address.toString()
);
```
**Python**
```python
address = GUI.browseVISA();

# Need to check that it isn't "None"
print(
    "You chose: %s" 
    % "Nothing" if address is None else address.toString()
);
```

![](https://i.imgur.com/sDp1e77.png)

## VISA and VISADevice Classes
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

The `VISA` class is completely static and provides a unified means of attempting to establish communications with an instrument at a given address. Basically, it acts as our gateway to the low-level hardware libraries for communicating over the various protocals (ie GPIB, USB, Serial etc). For more details on this, please refer to the structural overview page.

All instrument classes derive from the `VISADevice` base class. This provides the basic functionality used to write to and read from the instrument. For instance, we could connect to our Keithley 2450 using `VISADevice` and then use it to send the SCPI commands that it uses directly like so:

```java
VISADevice instrument = new VISADevice(new GPIBAddress(0, 15));

instrument.write("MEASURE:VOLT?");
double voltage = instrument.readDouble();
// === OR ===
double voltage = instrument.queryDouble("MEASURE:VOLT?");
```
The `K2450` class then builds on this foundation by packing all these SCPI commands into aptly named methods like so:
```java
public class K2450 extends VISADevice {
    ...
    public double getVoltage() {
        return queryDouble("MEASURE:VOLT?");
    }
    ...
}
```
thus sparing the user from having to know that `MEASURE:VOLT?` is the command to query the voltage value for a Keithley 2450.

## Abstract classes
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

This simple model of direct inheritance is not actually quite how things are done. In our previous example, we wrote that the class `K2450` extends the `VISADevice` class directly. In fact, it does not. There is another class in-between: `SMU`. The reasons for this should become clear after explaining what `SMU` is.

The class `SMU` is what is known as an "abstract" class. This means that it contains one or more methods that are themselves "abstract". If a method is abstract, it means that its name, return type and arguments are defined but it has no implementation (ie it has no code in it!). The result of this is that we cannot instantiate an SMU object since parts of it are missing!

However, this has the effect that if we were to create a class that extends `SMU`, we will be forced to implement those abstract methods. For example, the first few abstract methods in `SMU` are:
```java
public abstract class SMU extends VISADevice {
    ...
    public abstract double getVoltage();
    public abstract double getCurrent();
    public abstract void setVoltage(double voltage);
    public abstract void setCurrent(double current);
    ...
}
```
The results is that now when we create the `K2450` class:
```java
public class K2450 extends SMU { ... }
```
we will be required to implement the functions `getVoltage()`, `getCurrent()`, `setVoltage(...)`, `setCurrent(...)` or else we will get an error and our code will not compile or run.

This means that we can actually treat a `K2450` object as simply an `SMU` object:
```java
SMU smu = new K2450(new GPIBAddress(0,15));
```
The result is that we can freely swap out `K2450` for any other `SMU` class, for example `K236`, and the rest of the code will not see any difference. That is to say, as far as java is concerned they are both just `SMU` objects and both provide the same standard set of methods (ie `getVoltage()`, `getCurrent()` etc) as defined by the `SMU` abstract class. It cannot see that they are a `K2450` and `K236` respectively.

However, not all methods in `SMU` are abstract. Since it is implied and required that extending classes will implement all the abstract methods, non-abstract (referred to as "concrete") methods can be made that make calls to these not-yet existent methods to perform more complex functions, such as sweeps:

```java
public IVPoint[] doSweep(Source source, double[] values, long delay, boolean symmetric) {
    ...
}

public IVPoint[] doLinearSweep(Source source, double min, double max, int numSteps, long delay, boolean symmetric) {
    ...
}

public IVPoint[] doLogarithmicSweep(Source source, double min, double max, int numSteps, long delay, boolean symmetric) {
    ...
}
```
Therefore, by extending the `SMU` class we get some additional, standard functionality for "free".

This all has four huge advantages:
1. All `SMU` classes will have the same set of methods for users to use, meaning they only need to learn how to control one SMU to know how to control all SMUs

2. Java can consider all the different `SMU` classes simply as `SMU` and can ignore the specifics of make/model etc, allowing for any SMU to be swapped out for a new one without having to change the rest of your code

3. Future work to extend this library will be forced to comply with the standards set out by the `SMU` class, ensuring all future classes written by other authors are not half-arsed implementations that end up breaking people's code.

4. Extending and properly implementing classes will get some standard functionality (like sweeps) for "free".

The same concept used here for SMU instruments also applies to almost every other type of instrument controllable with `JISA`, including:
* Source-Measure Units
* Temperature Controllers
* Lock-In Amplifiers
* DC Power Supplies
* Voltage Pre-Amplifiers

This interchangability extends even the the idea of SMUs with multiple channels. Such instruments extend the `MCSMU` class which in-turn extends `SMU`, offering all the same functions but requiring you to specify which channel you are referring to.

To allow for the straight-forward exchange of multiple SMUs with a Multi-Channel SMU you can extract each channel from an `MCSMU` object as its own virtual `SMU` object like so:
```java
MCSMU multiChannel = new K2600B(new GPIBAddress(0, 14));
SMU   channel0     = multiChannel.getChannel(0);
SMU   channel1     = multiChannel.getChannel(1);
```
thus allowing you to control each channel as if it was a separate SMU. The obvious advantage of this is that if we had two SMUs and at some point they get replaced with a two-channel SMU, the code will only require minimal change:
```java
SMU smu1 = new K2450(new GPIBAddress(0,15));
SMU smu2 = new K236(new GPIBAddress(0,16));

IVPoint[] p1 = smu1.doLinearSweep(SMU.Source.VOLTAGE, 0, 10, 5, 500, false);
IVPoint[] p2 = smu2.doLinearSweep(SMU.Source.VOLTAGE, 0, 10, 5, 500, true);
```
would only need to change to:
```java
MCSMU smu  = new K2600B(new GPIBAddress(0,14));
SMU   smu1 = smu.getChannel(0);
SMU   smu2 = smu.getChannel(1);

IVPoint[] p1 = smu1.doLinearSweep(SMU.Source.VOLTAGE, 0, 10, 5, 500, false);
IVPoint[] p2 = smu2.doLinearSweep(SMU.Source.VOLTAGE, 0, 10, 5, 500, true);
```

## *"Yes but Will, why didn't you write it in Python?"*
<p align="right"><a href="#instrument-basics">Top ↑</a></p>

Simply put, everything I talked about in the last section, Python cannot do. It doesn't allow for proper abstractification and generally lacks the rigidity that is needed for creating a well maintainable library.

Python has a "live and let live" attitude to coding. It works very well for projects with a single developer, allowing you to quickly hack together a program to do what you want. However, it falls down when it comes to projects that are collaborative or in situations where you expect your code to be extended by someone else in the future. In this respect it is much like MATLAB. Personally, I have found that whenever I have come across something written in Python or MATLAB, it is usually easier for me to start from scratch than try to understand what's been written and extend it.

To highlight this, the closest to an abstract method you can get in Python is to make the base method simply throw an exception so if extending classes do not override the method then calling it will cause your program to crash. Therefore, an unimplemented method could go unused and thus un-noticed for years before someone uses it and everything blows up, with the user mostly clueless about why it just won't work. This is in stark contrast to Java where the code will not even compile unless all required methods are implemented, thus forcing you to implement everything you are supposed to.

The reason for this is that Python has a very weak implementation of object orientation. Part of the OO philosophy is designed to provide an in-code means of aiding collaborative work. To Python, this would be considered "hand-holding" and is thus not implemented in favour of a simplified syntax.

(Not to mention that this simplified syntax somehow ends up being simply awful and its execution is one of the slowest and most inefficient on the planet.)

Java has a much more strongly team-focussed outlook, providing the basic structures needed to define your own order and make sure future work doesn't stray from the path you set at the beginning. Implementing many OO structures like interfaces, abstract classes and methods, generic classes and its self-documenting comment system "JavaDoc". Java developers also bend over backwards to maintain backwards compatibility (heh) with new versions of Java, unlike with Python where the "live and let live" policy allows them to freely break code with each new release (see version 2.7 -> 3.0 fiasco).

Java is also compiled. It first gets compiled to a generic machine code which then gets compiled to native machine code at run-time, thus maintaining platform independence whilst also boasting speeds equivalent to something written in C/C++. 

Syntax-wise, it takes the best parts of the C++ syntax whilst removing all the complications that normally come with such a low-level language, providing an experience that is really only slightly more complex than Python. It's in-built documenting system, called "JavaDoc", allows for documentation to be automatically generated as the code is written by use of special comments, further increasing the readability of code.

It is also worth nothing that writing a library in Java offers the ability to import and use it in many different languages, including:
* Java (duh)
* Python (using Jython interpreter)
* Even gosh-darn MATLAB (since MATLAB is written in Java)

Therefore, writing the library in Java provides much more flexibility in how it can be used, allowing it to be used in multiple different languages despite only be written in one of them.

Last point asside, the choice largely boiled down:

* Python has a slightly more gradual learning-curve in the short term, but will likely cause crappy, unreadable, broken code in the long-run as other people try to extend the library.

* Java has a slightly steeper learning-curve in the short term, but will ensure the library has a long life and make sure extensions to it are consistent with the already existing code, even after those who originally worked on it are no-longer around to help.

So to conclude, I LIKE JAVA OKAY.