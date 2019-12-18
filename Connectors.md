<p align="center"><img src="https://i.imgur.com/QHPbpNB.png"/></p>

# Connectors <!-- omit in toc -->

`Connector` objects are GUI elements that allow the user to connect to an instrument of their choosing by selecting which driver to use and their address. These can be narrowed to down to only allow connections to certain types of instrument (ie `SMU`, `TC`, `VMeter`, etc) or even so far as to requiring a single specific driver.

### Contents

1. [Creating a Connector Element](#creating-a-connector-element)
2. [Using ConnectorGrid Objects](#using-connectorgrid-objects)
3. [Saving to a ConfigStore](#saving-to-a-configstore)
4. [Onwards using Configuators](#onwards-using-configuators)

## Creating a `Connector` Element

To create a `Connector` element for one of the normal instrument types, all you need to do is instantiate one of the pre-defined `Connector` classes. For instance, if we wanted to connect to a `VMeter` then we would instantiate `Connector.VMeter` like so:

**Java**

```java
Connector<VMeter> connector = new Connector.VMeter("Voltmeter Connector");
```

**Kotlin**

```kotlin
val connector = Connector.VMeter("Voltmeter Connector")
```

**Python**

```python
connector = Connector.VMeter("Voltmeter Connector")
```

Then by making it show itself:

```java
connector.show();
```

we get:

<p align="center"><img src="https://i.imgur.com/0WFZAML.png"/></p>

In the "Driver" drop-down menu the user gets to choose from all available `Instrument` driver classes that qualify as being a `VMeter`. When the user has selected a driver, entered the address and pressed "Apply" causing it to successfully connect, you can then extract the `Instrument` object (in this case a `VMeter` object) itself by use of `get()` like so:

```java
VMeter voltMeter = connector.get();
```

If the `Connector` object is not connected to anything it will return `null` instead. Alternatively, you can check if it's connected or not using `isConnected()` like so:

```java
boolean connected = connector.isConnected();
```

The other standard types include:

```java
Connector.SMU(...);
Connector.TC(...);
Connector.TMeter(...);
Connector.LockIn(...);
Connector.DPLockIn(...);
Connector.DCPower(...);
Connector.VPreAmp(...);
Connector.VMeter(...);
Connector.IMeter(...);
Connector.VSource(...);
Connector.ISource(...);
Connector.IVMeter(...);
Connector.IVSource(...);
```

Alternatively, you can manually specify which driver classes to use by directly instantiating a `Connector<>` object. For instance, if we only wanted to be able to connect to Keithley 2450s (ie using `K2450`):

**Java**

```java
Connector<K2450> connector = new Connector<>("Keithley 2450", K2450.class);
```

**Kotlin**

```kotlin
val connector = Connector("Keithley 2450", K2450::class.java)
```

**Python**

```python
connector = Connector("Keithley 2450", K2450)
```

## Using `ConnectorGrid` Objects

It is often useful to put multiple `Connector` objects together in `Grid`. This can obviously be done using a bog-standard `Grid` like so:

```java
Connector<SMU>    smu    = new Connector.SMU("SMU Connector");
Connector<TC>     tc     = new Connector.TC("TC Connector");
Connector<LockIn> lockIn = new Connector.LockIn("Lock-In Connector");
Grid               grid  = new Grid("Connectors", smu, tc, lockIn);

grid.show();
```

<p align="center"><img src="https://i.imgur.com/Zbwm8M5.png"/></p>

However, there is an extension to `Grid` called `ConnectorGrid` that makes things slightly easier. For instance it lets you add `Connector` objects easily with in-build method, turning out previous code into:

```java
ConnectorGrid     grid   = new ConnectorGrid("Connectors");
Connector<SMU>    smu    = grid.addSMU("SMU Connector");
Connector<TC>     tc     = grid.addTC("TC Connector");
Connector<LockIn> lockIn = grid.addLockIn("Lock-In Connector");

grid.show();
```

This then offers extra functionality like `connectAll()` which will do the same as the user clicking "Apply" on each `Connector` element.

```java
grid.connectAll();
```

A `ConnectorGrid` also comes with an in-built toolbar button that will allow the user to activate this `connectAll()` method themselves.

<p align="center"><img src="https://i.imgur.com/qlCsVro.png"/></p>

## Saving to a `ConfigStore`

Like with most user-configuration based `JISA` elements you can link both individual `Connector` objects as well as entire `ConnectorGrid` objects to a `ConfigStore`, allowing for the last entered settings to be saved upon exit and automatically loaded at next start-up.

For a `Connector` object, like most others, you need to provide both a config "key" (this is just a unique name that is used to label the parameters in the settings file), as well as the `ConfigStore` itself:

**Java**

```java
ConfigStore     config    = new ConfigStore("config-name");
Connector<SMU>  connector = new Connector.SMU("SMU Connector", "smu-1", config);
```

**Kotlin**

```kotlin
val config    = ConfigStore("config-name")
val connector = Connector.SMU("SMU Connector", "smu-1", config)
```

**Python**

```python
config    = ConfigStore("config-name")
connector = Connector.SMU("SMU Connector", "smu-1", config)
```

For a `ConnectorGrid` you do much the same:

```java
ConnectorGrid grid = new ConnectorGrid("Grid Name", "key", config);
```

then any `Connector` added to it using `addSMU`, `addTC` etc is automatically saved in the config.

## Onwards using `Configuators`

`Connector` objects allow the user to configure which instruments they want the program to use without having to change the code. However, going beyond this you may wish to allow them to control things to a finer degree. For instance, you may want them to specify which channel should be used on an `MCSMU` or what the range/limit settings should be.

For these sorts of things you should look into using `Configurator` objects. Information about these can be found on the ["Configurators" page](./Configurators)
