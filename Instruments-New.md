# Instruments

`JISA` is an object-oriented (OO) library, especially when it comes to instruments. For this reason, if you are unfamiliar with OO (ie objects and classes), then please read the OO tutorial page [here](./OO).

The basic idea of connecting to an instrument using `JISA` is that you create (or "instantiate") an object to represent it. The class of object you need to create depends on the make/model of the instrument. For example, a Keithley 236 is connected to by creating a `K236` object whereas a LakeShore 336 needs a `LS336` object. These are all referred to as `Instrument` objects.

When creating one of these objects you also need to provide it with an `Address` object to specify how the device is connected to the computer. The type of object here depends on the connection, for example if it's over GPIB then you need a `GPIBAddress` object whereas if it was over serial you'd need a `SerialAddress` object. You then give this as an argument when creating your `Instrument` object.

For example, connecting to a Keithley 236 over GPIB (address 24) and to a LakeShore 336 over serial (port 5):

**Java**

```java
K236  smu = new K236(new GPIBAddress(24));
LS336 tc  = new LS336(new SerialAddress(5));
```

**Kotlin**

```kotlin
val smu = K236(GPIBAddress(24))
val tc  = LS336(SerialAddress(5))
```

**Python**

```python
smu = K236(GPIBAddress(24))
tc  = LS336(SerialAddress(5))
```

### Contents
1. Examples
2. Instrument Classes
3. Address Classes

## Examples

Here's some examples of connecting to instruments, for a quick overview of what it should look like:

**Java**

```java
// Keithley 2450 over TCP-IP at 192.168.0.5:
SMU k2450 = new K2450(new TCPIPAddress("192.168.0.5"));

// ITC503 over GPIB at address 24
MSTC itc503 = new ITC503(new GPIBAddress(24));

// Keithley 2200 over serial, port 4
DCPower k2200 = new K2200(new SerialAddress(4));
```

**Kotlin**

```kotlin
// Keithley 2450 over TCP-IP at 192.168.0.5:
val k2450 = K2450(TCPIPAddress("192.168.0.5"))

// ITC503 over GPIB at address 24
val itc503 = ITC503(GPIBAddress(24))

// Keithley 2200 over serial, port 4
val k2200 = K2200(SerialAddress(4))
```

**Python**

```python
# Keithley 2450 over TCP-IP at 192.168.0.5:
k2450 = K2450(TCPIPAddress("192.168.0.5"))

# ITC503 over GPIB at address 24
itc503 = ITC503(GPIBAddress(24))

# Keithley 2200 over serial, port 4
k2200 = K2200(SerialAddress(4))
```

## Instrument Classes

For reference, all supported instruments and their corresponding classes are listed below:

| [](<>)                 | Model        | Type                        | Class     |
| ---------------------- | ------------ | --------------------------- | --------- |
| **Keithley**           | 236          | SMU (Single-Channel)        | `K236`    |
| [](<>)                 | 2400 Series  | SMU (Single-Channel)        | `K2400`   |
| [](<>)                 | 2450         | SMU (Single-Channel)        | `K2450`   |
| [](<>)                 | 2600B Series | SMU (Multi-Channel)         | `K2600B`  |
| [](<>)                 | 6430         | SMU (Single-Channel)        | `K6430`   |
| [](<>)                 | 2200         | DC Power Supply             | `K2200`   |
| [](<>)                 | 2182         | Voltmeter                   | `K2182`   |
| **Oxford Instruments** | ITC-503      | Temperature Controller      | `ITC503`  |
| [](<>)                 | IPS-120      | Magnet Controller           | `IPS120`  |
| [](<>)                 | ILM-200      | He Level Meter              | `ILM200`  |
| **Lake Shore**         | 336          | Temperature Controller      | `LS336`   |
| **Stanford Research**  | SR830        | Lock-In Amplifier           | `SR830`   |
| [](<>)                 | SR560        | Voltage Pre-Amp             | `SR560`   |
| **Eurotherm**          | 2408         | Temperature Controller      | `ET2408`  |
| **Pico Technology**    | USB-TC08     | Thermometer (Multi-Channel) | `USBTC08` |

## Instrument Addresses

To connect to an instrument, `JISA` needs to know where it is and how to talk to it. For example, it might be connected on address 20 over GPIB or it might be at `192.168.0.3` over TCP-IP.

To represent this, `JISA` uses `Address` objects. For each type of connection there is a relevant class. Below is listed all the available `Address` types in `JISA`. Parameters surrounded by `[ ... ]` are optional.

| Connection Type     | Address Class                             | Comments                 |
| ------------------- | ----------------------------------------- | ------------------------ |
| **GPIB**            | `GPIBAddress(board, address)`             |                          |
| [](<>)              | `GPIBAddress(address)`                    | Assume first GPIB board  |
| _Example_           | `GPIBAddress(0, 24)`                      | Board 0, Address 24      |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **Serial**          | `SerialAddress(portNumber)`               |                          |
| _Example_           | `SerialAddress(3)`                        | COM port 3               |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **USB-TMC**         | `USBAddress(board, vID, pID, sNo)`        |                          |
| [](<>)              | `USBAddress(vID, pID, sNo)`               | Assume first USB board   |
| _Example_           | `USBAddress(0x05E6, 0x2450, "5EA2")`      |                          |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **TCP-IP (VXI-11)** | `TCPIPAddress(board, host)`               |                          |
| [](<>)              | `TCPIPAddress(host)`                      | Assume first NIC         |
| _Example_           | `TCPIPAddress("192.168.0.2")`             | First NIC, IP Address    |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **TCP-IP (Raw)**    | `TCPIPSocketAddress(board, host, port)`   |                          |
| [](<>)              | `TCPIPSocketAddress(host, port)`          | Assume first NIC         |
| _Example_           | `TCPIPSocketAddress("192.168.0.2", 7777)` | 192.168.0.2 port 7777    |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **Modbus RTU**      | `ModbusAddress(port, unit)`               |                          |
| _Example_           | `ModbusAddress(3, 12)`                    | COM Port 3, Unit 12      |
| [](<>)              | [](<>)                                    | [](<>)                   |
| **VISA ID**         | `StrAddress(visaResourceID)`              | Convert from VISA address                         |
| _Example_           | `StrAddress("GPIB0::12::INSTR")`          | GPIB board 0, address 12 |


## Basic Instrument Functionality

While different instruments will obviously have different functions, they do all share a few. These are:

```java
instrument.getIDN();                 // Returns an identifying string
instrument.getAddress();             // Returns the address object used to connect
instrument.setTimeout(milliseconds); // Sets the timeout in milliseconds
instrument.close();                  // Closes the connection to the instrument
```

The `close()` method on each instrument will be automatically called when the object is no-longer being used (or if the program terminates normally) so you won't normally need to use it.

## Exceptions when Connecting

Connecting to an instrument can throw an exception. This will happen if something goes wrong with the connection. The most common example is if there is nothing to connect to, but other examples include using the wrong class to connect to an instrument or the connection breaking down before connection is fully established.

It is therefore advisable that you connect to your instrument within a `try...catch` (or `try...except`) block in your code. You could then use the `GUI` package to display an error message in the `catch` block and then exit the program. For example:

**Java**

```java
K2450 keithley;

try {

  // Attempt to connect
  keithley = new K2450(new GPIBAddress(0, 20))

} catch (Exception e) {

  // If it fails, show an error message and exit
  GUI.errorAlert("Connection Error", e.getMessage());
  System.exit(1);

}
```

**Kotlin**

```kotlin
var keithley: K2450

try {

  keithley = K2450(GPIBAddress(0, 20))

} catch (e: Exception) {

  GUI.errorAlert("Connection Error", e.message);
  exitProcess(1);

}
```

**Python**

```python
try:
  keithley = K2450(GPIBAddress(0, 20))

except Exception as e:
  GUI.errorAlert("Connection Error", e.getMessage())
  quit()
```


## Abstract Types

Each "type" of instrument is defined in `JISA` through a series of abstract definitions. Essentially what this means, is that each of the listed driver classes in the previous section are categorised based on what type of instrument they control.

These definitions require any class that claims to be of that type to implement a standard set of methods, thus ensuring that all instruments of the same type are usable, through `JISA`, in the same way. This allows for one make/model of a device to be swapped out for another of the same type without having to change the reset of your program.

These types are:

| Class      | Description                    |
| ---------- | ------------------------------ |
| `SMU`      | Source-Measure Unit            |
| `MCSMU`    | Multi-Channel SMU              |
| `TC`       | Temperature Controller         |
| `MSTC`     | Multi-Sensor TC                |
| `MSMOTC`   | Multi-Sensor + Multi-Output TC |
| `LockIn`   | Lock-In Amplifier              |
| `DPLockIn` | Dual-Phase Lock-In Amplifier   |
| `DCPower`  | DC Power Supply                |
| `VPreAmp`  | Voltage Pre-Amplifier          |
| `VMeter`   | Voltmeter                      |
| `IMeter`   | Ammeter                        |
| `VSource`  | Voltage Source                 |
| `ISource`  | Current Source                 |
| `IVMeter`  | Multimeter                     |
| `IVSource` | Voltage/Current Source         |

Therefore, you can simply type your instrument object by its abstract type instead of the full driver class name. For example, if we have a Keithley 2450 (`K2450`):

```java
SMU smu = new K2450(new GPIBAddress(20));
```

We have simply specified its type as `SMU`, this the program will consider it only as an `SMU` without anything specific to its make and model. Thus, this `smu` variable can be re-assigned to another `SMU` without issue:

```java
smu = new K236(new GPIBAddress(17));
```

## Channels as Virtual Instruments

To further this theme of interchangeability, `JISA` allows you to represent channels of multi-channel type instruments as individual virtual single-channel instruments. For example, an `MCSMU` with 2 channels can be represented as 2 individual `SMU` objects like so:

```java
MCSMU mcsmu    = new K2600B(new TCPIPAddress("192.168.0.2"));
SMU   channelA = mcsmu.getChannel(0);
SMU   channelB = mcsmu.getChannel(1);
```

This can also be done with multi-output temperature controllers, splitting each PID output controller into individual `TC` objects and for `MSTC` and `MSMOTC` objects you can extract each temperature sensor as a `TMeter` object.

```java
MSMOTC  tc     = new LS336(new SerialAddress(6));
TC      base   = tc.getOutput(0);
TC      stage  = tc.getOutput(1);

TMeter  sample = tc.getSensor(2);
TMeter  arm    = tc.getSensor(3);
```

These individual virtual instruments will now control their respective channel as if you were giving the relevant channel-specific commands to the multi-channel instrument object itself.

For example:

```java
channelA.setVoltage(15.5);
channelB.setCurrent(50e-3);

// == is the same as ==

mcsmu.setVoltage(0, 15.5);
mcmsu.setCurrent(1, 50e-3);
```

This lets you generalise your program so that it can be used with whatever combination of SMU channels the user wants. (ie two separate SMUs can be swapped out for a single 2-channel SMU and your code won't need to change).

**It is recommended that you always interact with multi-channel instruments this way.** Not only does it make your code more readable, but I also makes it easier to swap out instruments further down the road.

## Instrument Interfaces - Down the Rabbit Hole

**Warning: Here be dragons.** The information in this section is in no-way necessary for making programs in `JISA`. It is useful for creating extremely generalised code if should wish to though. It is mostly here for reference.

**_Seriously, if you don't understand any of this, that is normal, just turn away._**

Instrument type classification goes even further in `JISA` than the simple overview provided in the "Abstract Types" section.

Most instruments can be broken down into smaller components. For example, if you think about it, an SMU is the combination of a voltmeter, ammeter, voltage source and current source (or the combination of a multimeter and an IV-source). Therefore, if we wanted, we could use an `SMU` as any one of these.

To properly represent this, `JISA` employs a series of base types (called "interfaces" in Java). You will likely recognise most of them from the "Abstract Types" section.

| Class     | Description     |
| --------- | --------------- |
| `VMeter`  | Voltmeter       |
| `IMeter`  | Ammeter         |
| `VSource` | Voltage Source  |
| `ISource` | Current Source  |
| `TMeter`  | Thermometer     |
| `FMeter`  | Frequency Meter |

There are then classes that are made by combining these base types:

| Combined   |     | Base 1    |     | Base 2    |
| ---------- | --- | --------- | --- | --------- |
| `IVMeter`  | =   | `VMeter`  | +   | `IMeter`  |
| `IVSource` | =   | `VSource` | +   | `ISource` |

For example, taking the `SMU` type, we can draw a diagram:

![](https://i.imgur.com/Ii3oW4W.png)

The result of this, is that in a program we can now "reduce" an `SMU` into any of these base or combined types. For example, if we want to use an SMU simply as a voltmeter then we could use `asVoltmeter()` like so:

```java
VMeter vMeter = smu.asVoltmeter();
```

This will configure the SMU to source 0 current and measure voltage, returning itself as a `VMeter` object, thus allowing you to treat the SMU as if it were simply a voltmeter.
