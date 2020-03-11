

**Update:** You can now fairly easily get jisa to work in Python without needing to use Jython by installing the pyjisa package ([link](https://github.com/OE-FET/PyJISA)) via pip like so:

```
pip install git+https://github.com/OE-FET/PyJISA.git
```

Then you can import JISA simply like so:

```python
import pyjisa
pyjisa.load()

from jisa.devices import SR830, K2450
from jisa.addresses import GPIBAddress, TCPIPAddress

lockIn = SR830(GPIBAddress(30))
smu    = K2450(TCPIPAddress("192.168.0.12"))
```

# Writing Programs in Python
One of the advantages of writing a library that runs on the Java Virtual Machine (JVM) is that the JVM can actually run programs written in many different languages, not just Java, either by compiling other languages into java byte-code or by running an interpreter written in Java. An example of the latter is "Jython", a Python interpreter written in Java.

You can add Python support to IDEA, thus allowing it to understand both Java and Python, giving you a fully integrated environment in which to create `JISA` based Python scripts. You can also include the Jython library into your project and create a short Java program that then runs your code, allowing you to build executable `.jar` files as if you had written the program in Java.

## Making IDEA work with Python

### Install Jython
First of all, you should install Jython. You can download the installer from here:

[https://search.maven.org/remotecontent?filepath=org/python/jython-installer/2.7.1/jython-installer-2.7.1.jar](https://search.maven.org/remotecontent?filepath=org/python/jython-installer/2.7.1/jython-installer-2.7.1.jar)

Run the jar file (should work fine so long as you have Java installed). Make a note of where jython was installed to.
### Python Plugin for IDEA
Now you can include Python support in IDEA by installing the Python plugin. If you've ever used the PyCharm IDE before, this plugin essentially provides just the Python functionality from PyCharm, but inside IDEA. The result is that IDEA is now able to understand both Java and Python.

To install the plugin, on the welcome screen of IDEA, click "Configure" then "Plugins":

![](https://i.imgur.com/Lsn1Wjx.png)

Search for "Python" and install either the "Python" or "Python Community Edition" plugin (depending on whether you are using IDEA Ultimate or Community):

![](https://i.imgur.com/kxZ57tm.png)

Then let IDEA restart and you should now have Python language support within IDEA.

### Creating Python Projects
Now you should be able to create a new Java project with Python support. To do this, click "Create New Project" on the welcome screen, select "Java" on the left, then tick "Python" in the list of "Additional Libraries and Frameworks", like so:

![](https://i.imgur.com/PMqz3lY.png)

Underneath the list there will be an option for "Python SDK" when selecting the Python option. This should say "Jython". If it does not and Jython is not an option, then you will need to press the "..." button, then click the "+" and select "Python SDK":

![](https://i.imgur.com/MhYJ1Es.png)

 Select "Existing Environment", then for "Interpreter" you need to select the folder that Jython was installed to. IDEA might have automatically detected this and already have it listed in the drop down, or you might need to browse for it using the "..." button.

![](https://i.imgur.com/BsmThEB.png)

After pressing "OK" you should be able to continue creating the project as normal. You should now have an empty project. Like with Java projects, you will need to add the `JISA` library by dragging it into the project root folder then right-clicking and pressing "Add as Library...", the "OK":
![](https://i.imgur.com/y5ijFB5.png)
![](https://i.imgur.com/NrV7wMF.png)
## Creating Python Files
You should now be able to create a blank Python file by right-clicking on the `src` folder, going to "New" then "Python File" like so:
![](https://i.imgur.com/2bstkVV.png)

Congratulations, you now have a python file!

![](https://i.imgur.com/NbJElZt.png)
You can now execute your script by pressing `CTRL` + `SHIFT` + `F10` to create a profile, after which you can simply press the green "play button".

## Writing JISA code in Python
`JISA` works in Python much like it does in Java. For example, you will need to import each class that you intend to use. For example, if we need the `K2450` and `GPIBAddress` classes then we will need to write
```python
from JISA.Devices   import K2450
from JISA.Addresses import GPIBAddress
```
which now enables us to instantiate `K2450` and `GPIBAddress` objects like so
```python
from JISA.Devices   import K2450
from JISA.Addresses import GPIBAddress

smu = K2450(GPIBAddress(0,17))
smu.setVoltage(5.0)
smu.turnOn()
current = smu.getCurrent()
smu.turnOff()
print("A current of %e A flows under 5.0 V" % current)
```
IDEA will allow you to automatically import these classes by pressing `ALT` + `ENTER` after writing their names which can help if you struggle to remember which part of the `JISA` package a class is found.

You will likely want to import some other Java classes such as `Math` like so:
```python
from java.lang          import Math  # High precision maths functions
```
Here's some example code to sweep an SMU in voltage and record current:
```python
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
You are fully able to use any part of `JISA` in Python, including the GUI elements. When you first use a GUI element, the GUI thread will being running, and won't stop just because you have no windows open. Therefore, you need to be careful to make sure that your program exits properly. For example, whichever element is acting as your main window should be set to cause the program to exit upon closing:
```python
tabs = Tabs("Main Window")
tabs.setExitOnClose(True) # Exit when this window is closed
tabs.show()
```
otherwise the program will keep running even when all windows are closed and it appears to be gone. It may be more appropriate in some cases to just end the program like so:
```python
quit()
```
For example, we can make a plot-based temperature logger:
```python
# Import JISA classes
from JISA.GUI           import GUI, Plot, Colour
from JISA.Devices       import LS336
from JISA.Addresses     import SerialAddress
from JISA               import Util

# Connect to temperature controller
tc   = LS336(SerialAddress(4))

# Create the plot and series
plot = Plot("Temperature Log", "Time [s]", "Temperature [K]")
data = plot.createSeries("Log", Colour.ORANGE)

# Program will terminate when plot is closed
plot.setExitOnClose(True)
plot.show()

# Take measurements every second for 100 seconds
time = 0.0
while time <= 100.0:
    data.addPoint(time, tc.getTemperature())
    Util.sleep(1000)
    time += 1.0

GUI.infoAlert("Complete", "Logging Finished", "100 second log complete")
```
For GUI elements where we need to specify code to run upon an event occuring (like a button being clicked), the easiest way to achieve this in Python is to write a separate method/function like so:
```python
from JISA.GUI import GUI, Fields

def buttonClick():
    GUI.infoAlert("Clicked", "Button Clicked", "The button was clicked")
    print("The button was clicked")

def main():
    fields = Fields("Inputs")
    fields.addButton("Click Me", buttonClick) # Call buttonClick() when button is clicked
    fields.show()

main()
```
This is the same as in Java where we reference another method instead of providing a lambda expression:
```java
import JISA.GUI.GUI
import JISA.GUI.Fields

public class Main {

    public static void main(String[] args) {
        Fields fields = new Fields("Inputs");
        fields.addButton("Click Me", Main::buttonClick); // Call Main.buttonClick() on click
        fields.show();
    }

    public static void buttonClick() {
        GUI.infoAlert("Clicked", "Button Clicked", "The button was clicked");
        System.out.println("The button was clicked");
    }

}
```
## Full Example with GUI
```python
# JISA classes that we are using
from JISA            import Util
from JISA.Addresses  import TCPIPAddress
from JISA.Devices    import K2600B
from JISA.Experiment import ResultList
from JISA.GUI        import GUI, Plot, Table, Fields, Grid, Colour

# Useful java classes for JISA
from java.lang          import Exception;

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
    
    global smu, results, minV, maxV, numV
    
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
    plot.createSeries().watch(results).setName("Sweep").setColour(Colour.RED)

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
Running this script gives:

![](https://i.imgur.com/v7Jz9Kd.png)

which after entering in some parameters and pressing "Start" gives us:

![](https://i.imgur.com/lvgh7vn.png)

## Compiling to a JAR File
Instead of writing individual scripts to run using Jython, you can create a small Java program that will read and execute your python code thus allowing you to compile it into an executable jar file.

To do this, you will need to create a `Main` Java class. Right click on the `src` folder and go to "New" then "Java Class". Call it "Main" and then copy the following into it:
```java
import JISA.PythonScript;

public class Main {

    public static void main(String[] args) throws Exception {

        PythonScript script = new PythonScript("Main.py");
        script.run();

    }

}
```
This is a very short Java program that will run the Python script called "Main.py". If the script you want to run is called something else then just change `"Main.py"` to whatever it actually is. Now that you have a main Java method, you can configure IDEA to compile your program into a jar file by right-clicking on your project root, then pressing "Open Module Settings".

From there, click on "Artifacts" then press the "+" button and select "JAR" > "From modules with dependencies..." 

![](https://i.imgur.com/qF9NlVT.png)

and select your project. Make sure to tell it to use your `Main` class as the main class.

![](https://i.imgur.com/6kbohGt.png)
![](https://i.imgur.com/Z47hUAG.png)
![](https://i.imgur.com/1iu0LYA.png)

Now you can choose where the jar file gets saved to by selecting the output directory, and you can make the jar file be re-compiled each time you build the project by ticking the box like so:

![](https://i.imgur.com/lTNV1nz.png)

Now every time you press the green hammer button (![](https://i.imgur.com/XNMmVlp.png)) the jar file will be compiled, allowing you to run your Python program by simply double-clicking the jar file. This jar file will run on any computer with Java installed, with no need to install Jython (since the Jython interpreter is included in the `JISA` library itself).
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
For structures that require you to specify code to run (for example, adding a toolbar button to a `Grid`), you use a lambda expression in Java. In Python you do the same, except that Python's implementation of Lambdas is not as flexible. Specifically, they can only contain one line of code and use a slightly different syntax.

In Python you write a lambda like so:
```python
lambda arg1, arg2 : doSomethingWith(arg1, arg2);
```
which would be the same as, in Java:
```java
(arg1, arg2) -> doSomethingWith(arg1, arg2);
```
However, in Java, you can define lambdas with multiple lines, allow you to write full-on anonymous methods like so:
```java
(arg1, arg2) -> {
    int value1 = arg1 * arg2;
    int value2 = arg1 / arg2;
    return doSomethingWith(value1, value2);
};
```
This isn't possible in Python, instead you would need to define the code in another method and reference it like so:
```python
def myFunction(arg1, arg2):
    value1 = arg1 * arg2
    value2 = arg1 / arg2
    return doSomethingWith(value1, value2)

l = lambda arg1, arg2: myFunction(arg1, arg2)

# Or since arguments of lambda match that of the function:
l = myFunction
```
For example, if you were to add a toolbar button to a `Grid` you could write:
```python
def whenClicked():
    print("Button was clicked")
    GUI.infoAlert("Clicked", "Cliked", "Button Clicked!")

grid.addToolbarButton("Button", whenClicked)
```
instead of:
```python
grid.addToolbarButton("Button", lambda: whenClicked()))
```
This is the same as using the reference to a method in Java that matches the lambda arguments like so:
```java
grid.addToolbarButton("Button", this::whenClicked);
```
or in a simple Kotlin program:
```kotlin
grid.addToolbarButton("Button", ::whenClicked)
```
This might be the simplest way of implementing these sorts of arguments.
