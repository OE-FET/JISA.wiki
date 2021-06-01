# Writing new VISA Drivers

If you want to use `JISA` but the instrument you wish to control does not yet have a driver class written for it then fear not, for you can write one yourself! The only snag is that if you want your driver to be included into the `JISA` library then you _must_ write it in Java because I do not want the library to become a mish-mash of different languages (for my own sanity if nothing else).

That being said, it is perfectly possible to extend the library using Kotlin or Python, so long as you're not intending on sharing your work. In this tutorial, however, we will stick to Java.

## Communication Base Classes

The first thing you need to figure out is how communication is performed to/from your instrument. Instruments so-far covered by `JISA` communicate in one of three ways:

1.  Via text sent over GPIB/serial/TCP-IP/USB etc. So-called "VISA" type communication.
2.  Using an industry standard called MODBUS-RTU.
3.  By use of a black-box native library.

For each of these, there is a base-class to extend that will provide you with the necessary functionality. For VISA-type instruments you will want to extend `VISADevice`, for MODBUS-RTU there's `ModbusRTUDevice` and for native libraries there's `NativeDevice`.

In this tutorial we will focus of `VISADevice` as it is  likely that you're wanting to use this. For the other two, evertying fomr "Implementing an Interface" onwards will apply, just the specifics of what you write in the methods and how you connect will be different.

## Extending `VISADevice`

In `JISA`, interfacing with VISA is done via the `VISADevice` class. Instantiating a `VISADevice` object, and giving it the relevant `Address` object will cause `JISA` to open a connection to the instrument (either using VISA, or by it stepping it and pretending to be VISA when VISA inevtiably fails). The object then represents that connection giving you access to `read`, `write` and `query` methods:

```java
VISADevice instrument = new VISADevice(new GPIBAddress(2));
String     response   = instrument.query("*IDN?");
double     voltage    = instrument.queryDouble("MEASURE:VOLTAGE?");
int        state      = instrument.queryInt("OUTPUT:ENABLED?");
instrument.write("OUTPUT:ENABLED 1");
```

The idea then is to extend `VISADevice`, adding methods that use these basic I/O methods to perform pre-defined actions, for instance:

```java
  public double getVoltage() throws IOException {
    return queryDouble("MEASURE:VOLTAGE?");
  }
```

First things first, we need create our class. By extending `VISADevice` you will be required to implement a constructor that passes an `Address` object onto the `super`/parent constructor:

```java
public class MyInstrument extends VISADevice {

  public MyInstrument(Address address) throws IOException {
    super(address);
  }

}
```

Now, often you will find that simply connecting to an instrument is not enough, you also need to configure various communication parameters. If, for example, you can connect to your instrument using serial you will need to specify what the serial parameters are (ie baud rate etc) and you will likely need to specify message terminators etc.

This is done using a set of built-in methods from `VISADevice`. The best idea is to put these configuration calls in the constructor after our `super()` call, so that everything that is done with the object happens after it's already been correctly configured.

```java
public class MyInstrument extends VISADevice {

  public MyInstrument(Address address) throws IOException {

    super(address);

    // Set serial port parameters
    setSerialParameters(
      9600,                     // Baud rate
      8,                        // Data bits
      Connection.Parity.NONE,   // Parity check
      Connection.StopBits.ONE,  // Stop bits
      Connection.Flow.NONE      // Flow control
    );

    // Automatically append \n to all messages sent since the instrument
    // expects us to do this to indicate the end of a message
    setWriteTerminator("\n");

    // Consider \n to mean the end of a response from the instrument
    setReadTerminator("\n");

    // Remove any "\n" from responses after reading
    addAutoRemove("\n");

  }

}
```

This is important because if, say, the read termination character was not set correctly then all `read()` and `query()` methods will time-out waiting for a response from the instrument (ie they will assume the instrument is still transmitting its message if they don't see the read termination character).

Below is listed all of these types of methods:

```java
// Append this to all messages sent to instrument
setWriteTerminator(String terminator);

// Sets which character means "end of message" from the instrument
// read() will keep trying to read data from the instrument until this is found
// so if this is incorrect then all read() operations will timeout.
setReadTerminator(String character);

// Same as above, but the character is a numerical ascii code because reasons
setReadTerminator(long characterCode);

// Remove all instances of this from messages received (normally used to remove
// termination characters after the message has been read)
addAutoRemove(String toRemove);

// Sets how long JISA should wait for a response before giving up (in milliseconds)
setTimeout(int milliseconds);

// Sets how many times a read should be automatically re-attempted before giving up
setRetryCount(int attempts);

// Sets whether to use the GPIB EOI line (GPIB only, no effect otherwise)
setEOI(boolean useEOI);

// Sets which serial parameters to use (Serial only, no effect otherwise)
setSerialParameters(
  int baud,
  int dataBits,
  Connection.Parity parity,
  Connection.StopBits stopBits,
  Connection.Flow flowControl
)
```

## Write, Read and Query

`VISADevice` provides us with a set of I/O methods. These are:

```java
VISADevice device = new VISADevice(new SerialAddress("COM5"));

device.write(message, ...);

String message  = device.read();
int    message  = device.readInt();
double message  = device.readDouble();

String response = device.query(message, ...);
int    response = device.queryInt(message, ...);
double response = device.queryDouble(message, ...);
```

The `query...()` methods perform a `write(...)` immediately followed up by a `read()`, returning the read value. It is best to use these if you are expecting a response from a command as it will prevent other threads writing/reading to/from your device between the write and read of the query (ie it thread-locks).

Each `...` indicates that you can use formatting parameters, for instance:

```java
device.write("SET VOLTAGE %e", voltageValue);
```

For both `read()` and `query()` we have extra methods that convert the returned string into either an integer or double.

## Checking Instrument Make/Model

Next you will likely want to add a check to the constructor to make sure the instrument you've connected to is actually the make/model that your driver is designed for. To do this, you should query the instrument for some sort of identification string (normally done by sending `"*IDN?"`).

For instance, if we know the correct instrument would respond to `"*IDN?"` with `"Manucorp Instrumentblurg Model 12345, Rev 1348473"` then we could check to make sure the response contains the words "Instrumentblurg Model 12345" and throw a `DeviceException` if it doesn't like so:

```java
public class MyInstrument extends VISADevice {

  public MyInstrument(Address address) throws IOException, DeviceException {

    super(address);

    setSerialParameters(...);

    setWriteTerminator("\n");
    setReadTerminator("\n");
    addAutoRemove("\n");

    String idn = query("*IDN?");

    if (!idn.contains("Instrumentblurg Model 12345")) {
      throw new DeviceException("This is not a model 12345!");
    }

  }

}
```

This way, your driver cannot be used to try and control an instrument that it is not designed to control (and lead to potentially disastrous real-world consequences).

## Implementing an Interface

As mentioned before, the idea is that we want to write some methods that wrap around these `write`, `query` etc methods to perform standard actions. However, what these methods should be called, what arguments they should and how they should be implemented is very important in the context `JISA`. This is because of the core aims of the project is to standardise how instruments are implemented.

To make sure your driver is compliant with these standards (thus allowing it to be used with the rest of the library) you should implement one of the standard instrument interfaces. For example, if your instrument is an SMU it should implement the `SMU` interface.

Below is a list of all the interfaces currently available:

| Instrument Type                                     | Interface  |
| --------------------------------------------------- | ---------- |
| Voltmeter                                           | `VMeter`   |
| Ammeter                                             | `IMeter`   |
| Multimeter                                          | `IVMeter`  |
| Voltage Source                                      | `VSource`  |
| Current Source                                      | `ISource`  |
| Multi Source                                        | `IVSource` |
| DC Power Supply                                     | `DCPower`  |
| SMU (single channel)                                | `SMU`      |
| SMU (multi channel)                                 | `MCSMU`    |
| Thermometer (single sensor)                         | `TMeter`   |
| Thermometer (multi sensor)                          | `MSTMeter` |
| Temperature Controller (single sensor)              | `TC`       |
| Temperature Controller (multi sensor)               | `MSTC`     |
| Temperature Controller (multi sensor, multi output) | `MSMOTC`   |
| Lock-In Amplifier                                   | `LockIn`   |
| Dual-Phase Lock-In                                  | `DPLockIn` |
| Voltage Pre-Amplifier                               | `VPreAmp`  |

When you have chosen the most appropriate interface(s) you should then make your class implement them by adding `implements ...`. For example, if our instrument was a DC power supply:

```java
public class MyInstrument extends VISADevice implements DCPower {

  public MyInstrument(Address address) throws IOException, DeviceException {
    ...
  }

}
```

This will then require you to implement the standard `DCPower` methods. If you are using IDEA you can press `ALT` + `ENTER` on the class name and select `implement methods` to automatically generate a blank set of methods:

```java
public class MyInstrument extends VISADevice implements DCPower {

  public MyInstrument(Address address) throws IOException, DeviceException {
    ...
  }

  @Override
  public void turnOn() throws IOException {

  }

  @Override
  public void turnOff() throws IOException {

  }

  @Override
  public boolean isOn() throws IOException {
    return false;
  }

  @Override
  public void setVoltage(double voltage) throws IOException {

  }

  @Override
  public void setCurrent(double current) throws IOException {

  }

  @Override
  public double getVoltage() throws IOException {
    return 0;
  }

  @Override
  public double getCurrent() throws IOException {
    return 0;
  }

}
```

## Exception Types

Generally, your driver should only every throw either an `IOException` or a `DeviceException`. You should throw an `IOException` if there's been some sort of communications error. For example, the connection timed-out or the instrument responded in an unexpected way to a command. For instance, if you ask for whether the instrument is on or off and it responds with something other that `0` or `1`:

```java
public boolean isOn() throws IOException {

  int response = queryInt("OUTPUT:ENABLED?");

  switch (response) {

    case 0:
      return false;

    case 1:
      return true;

    default:
      throw new IOException("Invalid response from instrument.");

  }

}
```

You should throw a `DeviceException` if the user has tried to perform an action that is not compatible with your instrument. For example, if they try to set a voltage that is outside the range of allowed values. For example, let's say that range is -100 to +100 V:

```java
public void setVoltage(double voltage) throws IOException, DeviceException {

  if (!Util.isBetween(voltage, -100, +100)) {
    throw new DeviceException("Voltage values must be between -100 and +100 Volts");
  }

  write("SOURCE:VOLTAGE %e", voltage);

}
```

## Fully Finished Example:

```java
/**
 *  IB12345 - Instrument driver class for InstrumentBlurg 12345 DC power supplies.
 */
public class IB12345 extends VISADevice implements DCPower {

  public IB12345(Address address) throws IOException {

    super(address);

    setSerialParameters(
      9600,                     // Baud rate
      8,                        // Data bits
      Connection.Parity.NONE,   // Parity check
      Connection.StopBits.ONE,  // Stop bits
      Connection.Flow.NONE      // Flow control
    );

    setWriteTerminator("\n");
    setReadTerminator("\n");
    addAutoRemove("\n");

    String idn = query("*IDN?");

    if (!idn.contains("Instrumentblurg Model 12345")) {
      throw new DeviceException("This is not a model 12345!");
    }

  }

  @Override
  public void turnOn() throws IOException {
    write("OUTPUT:ENABLED 1");
  }

  @Override
  public void turnOff() throws IOException {
    write("OUTPUT:ENABLED 0");
  }

  @Override
  public boolean isOn() throws IOException {

    int response = queryInt("OUTPUT:ENABLED?");

    switch (response) {

      case 0:
        return false;

      case 1:
        return true;

      default:
        throw new IOException("Invalid response from IB12345.");

    }

  }

  @Override
  public void setVoltage(double voltage) throws IOException, DeviceExeption {

    if (!Util.isBetween(voltage, -100, +100)) {
      throw new DeviceException("Voltage values must be between -/+100 V");
    }

    write("SOURCE:VOLTAGE %e", voltage);

  }

  @Override
  public void setCurrent(double current) throws IOException, DeviceExeption {

    if (!Util.isBetween(current, -1, +1)) {
      throw new DeviceException("Current values must be between -/+1 A");
    }

    write("SOURCE:CURRENT %e", current);

  }

  @Override
  public double getVoltage() throws IOException {
    return queryDouble("MEASURE:VOLTAGE?");
  }

  @Override
  public double getCurrent() throws IOException {
    return queryDouble("MEASURE:CURRENT?");
  }

}
```
