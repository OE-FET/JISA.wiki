
# Using JISA in Python
One of the advantages of writing `JISA` in Java is that the Java Virtual Machine (JVM) is actually capable of running many different languages, including Python, by compiling them to Java byte-code. The result of this is that the program will have access to anything that Java does, allowing for a library written in Java to be used in a wide array of different languages.

For Python, this is currently best implemented with Jython interpreter. This is simply the Python interpreter but written and compiled from Java (instead of C++ and Python like the standard interpreter, called "CPython"). Since this interpreter then runs on the JVM, it has access to everything java does, including `JISA`. (It can also run faster than CPython to boot since it can compile your python code into machine code).

In essence, this lets you import the `JISA` library and use its classes and methods as if it were written in Python itself. It's even possible to compile your Python code into Java byte-code as if you had written it in Java despite you not writing even a single line in Java (although we don't cover that here).

To start, make sure you have Jython installed. You can find the Jython project here:

[https://www.jython.org](https://www.jython.org)

You will also need a copy of the `JISA` library (the `JISA.jar` file), which you can download here:

[https://github.com/OE-FET/JISA/raw/master/JISA.jar](https://github.com/OE-FET/JISA/raw/master/JISA.jar)

If you are short on time, then skip to the second to last section to get the import code that you can just copy-paste directly into your script.

### Contents
1. [Writing a JISA Python Script](#writing-a-jisa-python-script)
2. [Using GUI Elements in Python](#using-gui-elements-in-python)
3. [Slight Differences when in Python vs Java](#slight-differences-when-in-python-vs-java)
4. [Copy-Paste Imports](#copy-paste-imports)
5. [Full Example](#full-example)

## Writing a JISA Python Script
<p align="right"><a href="#using-jisa-in-python">Top ↑</p>

The first thing to do is to add the library to your python path (the places python looks for modules). This is done simply like so:
```python
import sys;
sys.path.append("/path/to/JISA.jar");
```
Now the python interpreter knows about `JISA`. Thus we can start importing the classes we want to use as if it were any old python library:
```python
from JISA.Devices    import K2450;       # Import the Keithley 2450 class
from JISA.Addresses  import GPIBAddress; # Import the GPIBAddress class
from JISA.Experiment import ResultList;  # Import the ResultList class
from JISA            import Util;
```
Now we can do our thing as usual. For example, to sweep voltage from 0 V to 60 V in 61 steps, taking voltage and current measurements at each stage:
```python
import sys;
sys.path.append("/path/to/JISA.jar");

from JISA.Devices    import K2450;       # Import the Keithley 2450 class
from JISA.Addresses  import GPIBAddress; # Import the GPIB address class
from JISA.Experiment import ResultList;  # Import the result list class
from JISA            import Util;        # Import the utility class

smu     = K2450(GPIBAddress(0,15));
results = ResultList(["Voltage", "Current"]);

# Set units of columns
results.setUnits(["V", "A"]);

# 0 to 60 in 61 equal steps
voltages = Util.makeLinearArray(0,60,61);

# Set SMU to source 0 V, configure ranges and enable
smu.setVoltage(0.0);
smu.useAutoRanges();
smu.setCurrentLimit(0.02);
smu.turnOn();

for v in voltages:

    # Tell SMU to source this voltage value
    smu.setVoltage(v);
    
    # Wait for 500 ms
    Util.sleep(500);
  
    # Take measurements and add to results
    results.addData([smu.getVoltage(), smu.getCurrent()]);

# Output data as a csv file
results.output("results.csv");
```

## Using GUI Elements in Python
<p align="right"><a href="#using-jisa-in-python">Top ↑</p>

When using GUI elements in Java, your main class needs to extend `GUI` so that the GUI thread is set-up properly. However, Python scripts do not have a "main" class. Therefore your only option is to use the `GUI.startGUI()`. Therefore you must make sure to import `GUI` and call this at the beginning of your script to make sure it doesn't crash out:
```python
import sys;
sys.path.append("/path/to/JISA.jar");

# Need to do this before importing any other GUI elements
from JISA.GUI import GUI;
GUI.startGUI();

# It's now safe to use and import GUI elements
from JISA.GUI import *;

plot = Plot("Title", "X Label", "Y Label");
plot.show();

# Since the GUI thread will keep running regardless
# we need to make sure that we force everything
# to terminate when our main window is closed
plot.setExitOnClose(True);
```
As mentioned in the above code, when we start the GUI thread by use of `GUI.startGUI()`, it will keep running until either `GUI.stopGUI()` is called or the program is made to terminate. The result of this is that if we missed off the last line in the above example, the program would continue to run even after the user had closed the plot window since the GUI thread would still be running (and thus keeping the program running).

This is why we needed to specify the `setExitOnClose` parameter to ensure that the program is forced to terminate when the plot window is closed.

## Slight Differences when in Python vs Java
<p align="right"><a href="#using-jisa-in-python">Top ↑</p>

There are some slight differences to bear in mind if you're making a switch from Java to Python (or trying to apply the documentation in the wiki to Python).

### Variable Argument Count
The first of these is that methods that take a variable number of arguments in Java will require you to specify those arguments in an array in Python.

For instance, to create a `ResultList` in Java:
```java
ResultList results = new ResultList("Column 1", "Column 2", "Column 3", ...);
```
However, in Python:
```python
results = ResultList(["Column 1", "Column 2", "Column 3", ...]);
```
As you can see, this effectively just leads us to put `[...]` around the arguments.
### True and False
The keywords reserved for representing true and false in java are:
```java
true
false
```
However, in Python they are capitalised for some reason:
```python
True
False
```
`¯\_(ツ)_/¯`.
### For Loops are For-Each Loops
In Java, like most other languages, for loop are actual for loops (as in how they are in C/C++). That is they take the form:
```java
for (int i = 0; i < 10; i++) {

}
```
This structure is **not** just a means of incrementing a number, it is actually a very generalised structure where the first section denotes some initial action, the second the condition to keep looping and the third being an action to take between each iteration.

For example, this could equally be done using a String:
```java
for (String str = "a"; !str.equals("aaaa"); str += "a") {
    System.out.println(str);
}
```
which would result in:
```
a
aa
aaa
```

Java also provides a sub-type of a for loop known as a "for-each" loop. This is a loop designed specifically to loop (or "iterate") over the contents of some sort of "collection". For example, an array.
```java
int[] elements = {1,5,4,7,2,3};

for (int element : elements) {
    System.out.println(element);
}
```
which would result in:
```
1
5
4
7
2
3
```
In Python, all `for` loops are actually for-each loops:
```python
elements = [1,5,4,7,2,3];

for element in elements:
    print(element);

```
will result in the same. As you can see the syntax is very similar, with the `:` in Java being substituted for `in` (and of course the variable typing in Java not being present in Python).

However, if you are after a more traditional for-loop you may run into issues. If you are simply iterating over integers then you can use the `range(...)` method to generate an array of integers to iterate over. However, for the more complex `for` structures as demonstrated with the `String`, you will probably have to make use of a `while` loop instead.
### Lambda Expressions
For structures that require you to specify code to run (for example, adding a toolbar button to a `Grid`), you use a lambda expression in Java. In Python you do the same, except that Python's implementation of Lambdas is not a flexible. Specifically, they can only contain one line and use a slightly different syntax.

In Python you write a lambda like so:
```python
lambda arg1, arg2 : doSomethingWith(arg1, arg2);
```
which would be the same as, in Java:
```java
(arg1, arg2) -> { doSomethingWith(arg1, arg2); }
```
However, as mentioned we cannot add any more lines the Python lambda, thus instead we must define a method with our desired functionality like so:
```python
def onClick():
    print("Button Clicked!");
    GUI.infoAlert("", "Clicked", "You Clicked It!");

grid = Grid("Title");
grid.addToolbarButton("Button", lambda: onClick());
```
In Java, if you have a method that matches the argument of the lambda, you can simply reference the method:
```java
grid.addToolbarButton("Button", this::methodName);
```
The same applied in Python:
```python
def onClick():
    print("Button Clicked!");
    GUI.infoAlert("", "Clicked", "You Clicked It!");

grid = Grid("Title");
grid.addToolbarButton("Button", onClick);
```
This might be the simplest way of implementing these sorts of arguments.
## Copy-Paste Imports
<p align="right"><a href="#using-jisa-in-python">Top ↑</p>

The best way to ensure everything is fine when importing `JISA` classes using Jython is to simply copy-and-paste the following to the top of your script. This will import every `JISA` class as well as other Java classes that are useful (ie `Color` from JavaFX for defining plots colours).
```python
import sys;
sys.path.append("/path/to/JISA.jar");

# Start with GUI
from JISA.GUI import GUI;
GUI.startGUI();

# Import everything else
from JISA.Addresses  import *;
from JISA.Control    import *;
from JISA.Experiment import *;
from JISA.GUI        import *;
from JISA.VISA       import *;
from JISA            import Util;

# K2600B needs importing twice in Jython for some reason
# it will throw an exception the first time
try:
    from JISA.Devices import K2600B;
except:
    from JISA.Devices import K2600B;

# Now we can safely import the rest of the devices
from JISA.Devices       import *;

# Useful java classes for JISA
from javafx.scene.paint import Color; # Used for plot colours
from java.lang          import Math;  # Useful high-precision maths
from java.lang          import Exception;
```
Just copy-paste and change the `"/path/to/JISA.jar"` as needed. 

You could even save this as a script file and call  it from your other scripts by use of `execfile(...)`.

For example, from the Jython interpreter console:
```
Jython 2.7.0 (default:9987c746f838, Apr 29 2015, 02:25:11) 
[Java HotSpot(TM) 64-Bit Server VM (Oracle Corporation)] on java1.8.0_201
Type "help", "copyright", "credits" or "license" for more information.
```
```python
>>> execfile("/home/william/JISA.py")
```
```
Attempting to load drivers.
Trying VISA driver...                   Success.
Trying Linux GPIB (libgpib) driver...   Success.
Trying NI-GPIB (ni4882) driver...       Success.
Trying Serial driver...                 Success.
Trying Raw TCP-IP driver...             Success.
Successfully loaded 5 drivers.
```
```python
>>> smu = K2450(GPIBAddress(0,15));
```
Now, I can mess around with the SMU:
```python
>>> smu.turnOn();
>>> smu.setCurrent(5e-3);
>>> smu.getVoltage();
0.543632
>>> smu.isOn();
True
>>> smu.getSource();
CURRENT
>>> smu.getIDN();
u'KEITHLEY INSTRUMENTS,MODEL 2450,12345678,654321'
```
## Full Example
<p align="right"><a href="#using-jisa-in-python">Top ↑</p>

```python
# ================ Import Header From Wiki: =======================
import sys;
sys.path.append("/home/william/JISA/JISA.jar");

# Start with GUI
from JISA.GUI import GUI;
GUI.startGUI();

# Import everything else
from JISA.Addresses  import *;
from JISA.Control    import *;
from JISA.Experiment import *;
from JISA.GUI        import *;
from JISA.VISA       import *;
from JISA            import Util;

# K2600B needs importing twice in Jython for some reason
# it will throw an exception the first time
try:
    from JISA.Devices import K2600B;
except:
    from JISA.Devices import K2600B;

# Now we can safely import the rest of the devices
from JISA.Devices       import *;

# Useful java classes for JISA
from javafx.scene.paint import Color; # Used for plot colours
from java.lang          import Math;  # Useful high-precision maths
from java.lang          import Exception;
# ==================== Begin actual script: =======================
smu     = None
results = None
minV    = None
maxV    = None
numV    = None

def doMeasurement():

    smu.turnOff()

    voltages = Util.makeLinearArray(minV.get(), maxV.get(), numV.get())

    # Make sure we start at the first voltage value
    smu.setVoltage(voltages[0])
    smu.turnOn()
    
    for v in voltages:
        smu.setVoltage(v)
        Util.sleep(500)
        results.addData([smu.getVoltage(), smu.getCurrent()])
        
    # Turn off now we're done
    smu.turnOff()

def main():
    
    global smu
    global results
    global minV
    global maxV
    global numV
    
    # Connect to SMU
    try:
        smu = K2600B(TCPIPAddress("192.168.0.5"))
    except Exception as e:
        GUI.errorAlert("Error", "Connection Error", e.getMessage())
        quit()

    # Create results table to store data
    results = ResultList(["Voltage", "Current"])
    results.setUnits(["V", "A"])

    # Create plot and make it plot current vs voltage in red
    plot = Plot("Plot of Results", "Voltage [V]", "Current [V]")
    plot.watchList(results, 0, 1, "Sweep", Color.RED)

    # Create parameter inputs
    params = Fields("Parameters")
    minV   = params.addDoubleField("Start [V]")
    maxV   = params.addDoubleField("Stop [V]")
    numV   = params.addIntegerField("No. Steps")

    # Create grid and add inputs and plot to it
    grid = Grid("Sweep Program")
    grid.addAll(params, plot)


    grid.addToolbarButton("Start", doMeasurement)
    grid.setExitOnClose(True)
    grid.show()
    
main()
```
Executing this script using Jython gives us:

![](https://i.imgur.com/v7Jz9Kd.png)

which after entering in some parameters and pressing "Start" gives us:

![](https://i.imgur.com/lvgh7vn.png)