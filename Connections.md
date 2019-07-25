<p align="center"><img src="https://i.imgur.com/UEkG3QM.png"/></p>

# Connections

`Connection` objects are GUI elements that allow the user to connect to an instrument of their choosing by selecting which driver to use and their address. These can be narrowed to down to only allow connections to certain types of instrument (ie `SMU`, `TC`, `VMeter`, etc) or even so far as to requiring a single specific driver.

### Contents

1. [Creating a `Connection` Element](#creating-a-connection-element)
2. [Using `ConnectionGrid` Objects](#using-connectiongrid-objects)
3. [Saving to a `ConfigStore`](#saving-to-a-configstore)
4. [Onwards using `Configurators`](#onwards-using-configurators)

## Creating a `Connection` Element

To create a `Connection` element for one of the normal instrument types, all you need to do is instantiate one of the pre-defined `Connection` classes. For instance, if we wanted to connect to a `VMeter` then we would instantiate `Connection.VMeter` like so:

**Java**

```java
Connection<VMeter> connection = new Connection.VMeter("Voltmeter Connection");
```

**Kotlin**

```kotlin
val connection = Connection.VMeter("Voltmeter Connection")
```

**Python**

```python
connection = Connection.VMeter("Voltmeter Connection")
```

Then by making it show itself:

```java
connection.show();
```

we get:

![](https://i.imgur.com/0WFZAML.png)

In the "Driver" drop-down menu the user gets to choose from all available `Instrument` driver classes that qualify as being a `VMeter`. When the user has selected a driver, entered the address and pressed "Apply" causing it to successfully connect, you can then extract the `Instrument` object (in this case a `VMeter` object) itself by use of `get()` like so:

```java
VMeter voltMeter = connection.get();
```

If the `Connection` object is not connected to anything it will return `null` instead. Alternatively, you can check if it's connected or not using `isConnected()` like so:

```java
boolean connected = connection.isConnected();
```

The other standard types include:

```java
Connection.SMU(...);
Connection.TC(...);
Connection.TMeter(...);
Connection.LockIn(...);
Connection.DPLockIn(...);
Connection.DCPower(...);
Connection.VPreAmp(...);
Connection.VMeter(...);
Connection.IMeter(...);
Connection.VSource(...);
Connection.ISource(...);
Connection.IVMeter(...);
Connection.IVSource(...);
```

Alternatively, you can manually specify which driver classes to use by directly instantiating a `Connection<>` object. For instance, if we only wanted to be able to connect to Keithley 2450s (ie using `K2450`):

**Java**

```java
Connection<K2450> connection = new Connection<>("Keithley 2450", K2450.class);
```

**Kotlin**

```kotlin
val connection = Connection("Keithley 2450", K2450::class.java)
```

**Python**

```python
connection = Connection("Keithley 2450", K2450)
```

## Using `ConnectionGrid` Objects

It is often useful to put multiple `Connection` objects together in `Grid`. This can obviously be done using a bog-standard `Grid` like so:

```java
Connection<SMU>    smu    = new Connection.SMU("SMU Connection");
Connection<TC>     tc     = new Connection.TC("TC Connection");
Connection<LockIn> lockIn = new Connection.LockIn("Lock-In Connection");
Grid               grid   = new Grid("Connections", smu, tc, lockIn);

grid.show();
```

![](https://i.imgur.com/Zbwm8M5.png)

However, there is an extension to `Grid` called `ConnectionGrid` that makes things slightly easier. For instance it lets you add `Connection` objects easily with in-build method, turning out previous code into:

```java
ConnectionGrid     grid   = new ConnectionGrid("Connections");
Connection<SMU>    smu    = grid.addSMU("SMU Connection");
Connection<TC>     tc     = grid.addTC("TC Connection");
Connection<LockIn> lockIn = grid.addLockIn("Lock-In Connection");

grid.show();
```

This then offers extra functionality like `connectAll()` which will do the same as the user clicking "Apply" on each `Connection` element.

```java
grid.connectAll();
```

A `ConnectionGrid` also comes with an in-built toolbar button that will allow the user to activate this `connectAll()` method themselves.

![](https://i.imgur.com/qlCsVro.png)

## Saving to a `ConfigStore`

Like with most user-configuration based `JISA` elements you can link both individual `Connection` objects as well as entire `ConnectionGrid` objects to a `ConfigStore`, allowing for the last entered settings to be saved upon exit and automatically loaded at next start-up.

For a `Connection` object, like most others, you need to provide both a config "key" (this is just a unique name that is used to label the parameters in the settings file), as well as the `ConfigStore` itself:

**Java**

```java
ConfigStore     config     = new ConfigStore("config-name");
Connection<SMU> connection = new Connection.SMU("SMU Connection", "smu-1", config);
```

**Kotlin**

```kotlin
val config     = ConfigStore("config-name")
val connection = Connection.SMU("SMU Connection", "smu-1", config)
```

**Python**

```python
config     = ConfigStore("config-name")
connection = Connection.SMU("SMU Connection", "smu-1", config)
```

For a `ConnectionGrid` you do much the same:

```java
ConnectionGrid grid = new ConnectionGrid("Grid Name", "key", config);
```

then any `Connection` added to it using `addSMU`, `addTC` etc is automatically saved in the config.

## Onwards using `Configuators`

`Connection` objects allow the user to configure which instruments they want the program to use without having to change the code. However, going beyond this you may wish to allow them to control things to a finer degree. For instance, you may want them to specify which channel should be used on an `MCSMU` or what the range/limit settings should be.

For these sorts of things you should look into using `Configurator` objects. Information about these can be found on the ["Configurators" page](./Configurators)
