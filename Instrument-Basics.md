# Instrument Basics
This page is designed to give you an overview of how one establishes communications to a device using JISA as well as an overview of how the structure of the library works. Specifically:
* Connecting to instruments
* Basic control examples
* Searching for instruments using VISA
* VISA and VISADevice classes
* Abstract classes

## Connecting to instruments
The most basic thing to do, and probably first thing you will do, is to establish communications with an instrument. Before doing this, you need to know how your instrument is connected to your computer and any relevant address that might go with that.

For instance your device might be connected via:
* GPIB
* USB
* Ethernet TCP-IP
* Serial Port / RS232

To manage these different protocols and to allow JISA to know which one you are using, you will need to create an object representing its address on that protocol. These go like this:
```Java
new GPIBAddress( boardNumber, addressNumber );
new USBAddress( manufacturer, model, serial );
new TCPIPAddress ( address );
new SerialAddress ( comPortNumber );
```

For instance, if my instrument is connected via GPIB to the first GPIB card/adapter connected to the computer (ie board 0) and is set to be at address 15 then I would write:
```Java
new GPIBAddress(0, 15);
```
or if it is connected via TCP-IP on an ethernet cable at IP address ``192.168.0.5`` then I would write:
```Java
new TCPIPAddress("192.168.0.5");
```

Once we have figured out which address object to use and what parameters to supply it with, we can move on to instantiating an object to represent the instrument itself. For example, let us say we want to connect to a Keithley 2450 SMU on GPIB board 0, address 15, we would use the K2450 class like so:
```Java
K2450 smu = new K2450(new GPIBAddress(0,15));
```

Provided nothing goes wrong here, your connection is now established and the object `smu` is ready to be used to control your SMU.

## Basic control examples
The following is an example of something you might do using your newly instantiated K2450 object:
```Java
K2450 smu = new K2450(new GPIBAddress(0,15));             | Connect to instrument
                                                          |
// Set the SMU to source 5 V and switch on the output     | 
smu.setVoltage(5.0);                                      | Set to source 5 volts
smu.turnOn();                                             | Turn on the output
                                                          |
double voltage = smu.getVoltage();                        | Ask SMU for a voltage measurement
double current = smu.getCurrent();                        | Ask SMU for a current measurement
                                                          |
System.out.printf(                                        | Output the voltage and current to
    "A current of %e A flows under a bias of %e V\n",     | the terminal. %e specifies to output
    current,                                              | a number in scientific notation
    voltage                                               |
);                                                        |
                                                          |
SMU.DataPoint[] points = smu.performLinearSweep(          | Instruct the SMU to perform a linear sweep
    SMU.Source.VOLTAGE,                                   | of voltage from 0 V to 20 V in 10 steps
    0,                                                    | with a 500 ms delay before each measurement.
    20,                                                   |
    10,                                                   | Returns data as an array of SMU.DataPoint objects
    500                                                   | each containing a current and voltage value
);                                                        |
                                                          |
for (SMU.DataPoint point : points) {                      | Loop through each data point in the returned array
                                                          |
    System.out.printf(                                    | Output the data point to the terminal
        "A current of %e flows under a bias of %e V\n",   |
        point.current,                                    |
        point.voltage                                     |
    );                                                    |
}                                                         |
```

## Searching for instruments using VISA
If you are unsure on the address of your device you can ask VISA to supply you with an array of the addresses of all connected instruments that it can detect. This is done by use of `VISA.getInstruments()` like so:
```Java
InstrumentAddress[] addresses = VISA.getInstruments();
```

You can then loop through this array and output the raw VISA address as a string using `.getVISAAddress()` like this:
```Java
for (InstrumentAddress address : addresses) {
    System.out.println(address.getVISAAddress());
}
```

This will output something like:
```
ASRL0::INSTR
GPIB0::15::INSTR
GPIB0::30::INSTR
ASRL5::INSTR
```

You can then either work out from the raw VISA address which Address object and parameters you should use, or just copy and paste it into a `StrAddress` object:
```Java
K2450 smu = new K2450(new StrAddress("GPIB0::15::INSTR"));
// === OR ===
K2450 smu = new K2450(new GPIBAddress(0, 15));
```