# Saving and Loading Configurations
In most cases you will probably want to save configurations from your program. Ranging from instrument addresses to experiment parameters.

This is made easy by use of the `ConfigStore` class. This page serves as a guide on how to use `ConfigStore` objects.

## Getting Started
The first thing to do is instantiate a `ConfigStore` object. You do this by specifying a name for the config.
```java
ConfigStore config = new ConfigStore("ConfigName");
```
If a config with this name already exists, then its contents are loaded into the newly created `config` object, otherwise a new, blank config is created.

The actual data in the config is saved as a JSON file at:

**Windows**
```
C:\Users\<your username>\.config\ConfigName.json
```
**Linux/Mac**
```
~/.config/ConfigName.json
```

## Saving and Retrieving Parameters
Information is stored in a config using a key-value pair system. Each piece of information is given key, which acts as a label or variable name. When retrieving that was saved before, the key is used to refer to it.

For example, let's say we wanted to store the last "Minimum Voltage" value used, then we could store it with a key "minV" and then later retrieve it like so:
```java
double minVoltage = minVoltageField.get();
config.set("minV", minVoltage);
```
then later, when the program is run again...
```java
double lastMinVoltage = config.getDouble("minV");
```
For retrieving information there are several methods, which one you use depends on what kind of variable you want out:
```java
String  textData = config.getString("key");
int     intData  = config.getInt("key");
double  dblData  = config.getDouble("key");
boolean boolData = config.getBoolean("key");
```
You can check whether the config actually has the information you are looking for stored or not by use of `has(...)` like so:
```java
double lastMinVoltage = 0;

// If minV is there, then use that value, otherwise leave it as 0
if (config.has("minV")) {
    lastMinVoltage = config.getDouble("minV");
}
```

Every time you set a parameter, it is automatically written to the config file. Using `set(...)` with a key that already have a value will over-write that value with your new one.