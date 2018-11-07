# Overview: How it Works
The `JISA` library makes use of multiple native libraries to provide you with instrument control through a standardised interface. Here we shall cover the structure of the `JISA` library and the logic behind it.

Note that this is only intended for those who want to understand the structure of the library itself. This is by no means required for those simply looking to use the library.

## VISA, Drivers and Connections
There is a standard called "VISA" for instrument communications. Implementations of VISA are supposed to provide a standard means of communicating with instruments over multiple different protocols and hardware configurations.

In theory, if you make your program use a VISA library for its instrument communication then you should be fine regardless of whether you connect your device via GPIB, USB-TMC, Serial COM, TCP-IP, etc. However, the reality is that a lot of VISA implementations are either incomplete (ie missing protocols, like GPIB) or are very limited in platform compatibility (ie National Instruments VISA is torturous to install on Linux and even then it's likely half of it won't work because they haven't updated it since the dark ages).

Perhaps most ironically, in the case of platform incompatibility, the individual libraries for the various protocols that are meant to be covered by VISA work perfectly fine on their own, they are just not properly accessed by VISA due to sloppy programming (*cough* National Instruments *cough*). It is for this reason that `JISA` implements the idea of Drivers.

Consider the following situation: you are on a Linux machine and you have (after getting precariously close to throwing your monitor at a wall) managed to install National Instruments VISA library. However, for reasons us mere mortals cannot comprehend, NI decided that their GPIB implementation, in 2018, should use a USB library from 1998 that was removed from the Linux kernel in 2010 after years of kernel developers warning people not to use it because it was being removed. However, the Linux-GPIB library works perfectly fine with USB controllers, because it was written by sane human beings, NI-VISA simply won't use any GPIB implementation other than NI's own. Therefore, despite it being perfectly possible to control devices via GPIB on this system, NI-VISA is not able to.

If `JISA` were to assume that using VISA would give it complete access to all available protocols on the system, it would be locking itself off from GPIB connected instruments. Therefore, `JISA` uses interchangable drivers so that, in our case here, GPIB instruments can connect via Linux-GPIB whilst others connect via NI-VISA.

Currently, there are 4 drivers implemented:
* VISA
* Linux-GPIB
* NI-GPIB
* Serial

Each of these are implemented as a class, respectively:
* `VISADriver`
* `GPIBDriver`
* `NIGPIBDriver`
* `SerialDriver`

The purpose of a driver object is to generate `Connection` objects representing the connection to the desired instrument. As such, each driver offers two methods:
```java
// Attempt to establish contact with an instrument at the given address
Connection connection = driver.open(address);

// Return an array of detected instruments using this driver
StrAddress[] connected = driver.search();
```

The `Connection` object returned by `open(...)` provide the basic read and write methods (as well as various configuation options) for communicating with whatever is at the other end of the connection:
```java
connection.write("*IDN?");
String idn = connection.read();
connection.close();
```

When first accessed, the static `VISA` class takes these driver classes and tries to instantiate them. If successful (ie the driver works), they are stored statically for use. This allows `VISA` to provide two important functionalities:
1. Open instruments by automatically selecting which driver to use
2. Search for instruments across all available drivers

These are provided by

```java
// Search for attached devices
StrAddress[] addresses = VISA.getInstruments();

// Opens a connection to the instrument at the given address
Connection connection = VISA.openInstrument(...);
```

When `VISA.openInstrument(...)` is called, all available drivers are tried in-turn until one of them successfully connects to the instrument at the given address. If none of them work, an exception is thrown.

## VISADevice
To encapsulte the above processes, the class `VISADevice` exists to represent a connected instrument. As its constructor parameter it takes an address which it passes to `VISA.openInstrument(...)` in order to obtain a `Connection`. It looks something roughly like this:

```java
public class VISADevice {

    private Connection connection;

    public VISADevice(InstrumentAddress address) {
        connection = VISA.openInstrument(address);
    }

    public void write(String toWrite, Object... args) {
        connection.write(String.format(toWrite, args));
    }

    public String read() {
        return connection.read();
    }

    public String query(String toWrite, Object... args) {
        write(toWrite, args);
        return read();
    }

}
```

This allows connections to be made by simply instantiating a `VISADevice` object like so:

```java
VISADevice instrument = new VISADevice(new GPIBAddress(0,20));

instrument.write("MEAS:VOLT?");
String response = instrument.read();
double voltage = Double.valueOf(repsonse);
// == or ==
double voltage = instrument.queryDouble("MEAS:VOLT?");
```

Further to this, it allows classes to be created that extend `VISADevice` allowing for device functionality to be accessible through a set of more user-friendly functions instead of having to use `write(...)` and `read()` to manually send commands and receive responses.

```java
public class MySMU extends VISADevice {

    public MySMU(InstrumentAddress address) {
        super(address);
    }

    public double getVoltage() {
        return queryDouble("MEAS:VOLT?");
    }

}
```
Thus the following is now possible:
```java
MySMU smu = new MySMU(new GPIBAddress(0, 15));
double voltage = smu.getVoltage();
```

## Instrument Inheritance
It is rare for an instrument to extend `VISADevice` directly. Instead there are a series of abstract classes in-between. Abstract classes cannot be instantiated directly since they define methods that classes extending it must have but do not provide any implementation for them.

This is used to create abstract instrument types such as `SMU`, `LockIn`, `TController` etc. The result being that these abstract classes define a standard interface for instruments of the same type. Below is a diagram showing the simplified inheritance of the various device classes:

![](https://i.imgur.com/fq2PGdL.png)

However, in truth, this hierarchy is somewhat more complex. There are some more abstract classes that inherit from the other abstract classes to represent cases of that instrument type but with some extra functionality. For example, SMUs with multiple channels (`MCSMU`) or temperature controllers with multiple sensors and multiple outputs (`MSMOTController`). This, along with a more general overview of how `VISADevice` interacts with `VISA` and the four drivers is shown below:

![](https://i.imgur.com/bLa2VO8.png)