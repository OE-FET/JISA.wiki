# Using JISA in Python
It is possible to use the `JISA` library in Python instead of Java by use of "Jython".

Jython is a python interpreter written in Java, thus it allows you to use Java classes inside your python code.

You can download Jython from here:

http://www.jython.org/

## What to Write
Make sure you have a copy of JISA.jar:

https://github.com/OE-FET/JISA/raw/master/JISA.jar

Then you can do the following:
```python
import sys
sys.path.append("/path/to/JISA.jar")
```

Now you can use `JISA` in Python!
```python
import sys
sys.path.append("JISA.jar")

from JISA.Addresses  import GPIBAddress
from JISA.Devices    import SMU, K2450
from JISA.Experiment import ResultList
from JISA.GUI        import GUI, Plot

GUI.startGUI()

smu = K2450(GPIB(0,15))

smu.turnOff()
smu.setCurrent(50e-3)
smu.turnOn()
voltage = smu.getVoltage()

list = ResultList(["Voltage", "Current"])
list.setUnits(["V", "A"])

plot = Plot("Title", list)
plot.show()

points = smu.doLinearSweep(SMU.Source.VOLTAGE, 0, 5, 10, 500, True, list)

for p in points:
    v = p.voltage
    i = p.current

list.outputTable()
list.output("file.csv")
```
Congrats! Now you can use my lovely library in one of my least favourite languages!

## Running Your Code
Make sure to run your code using the Jython interpreter, not a standard Python interpreter.
```bash
jython code.py 
```
On Windows:
```bash
C:\jython2.7.0\bin\jython.exe code.py
```

## Comments
As you might have noticed, not much really changes when using `JISA` in Python. Really there's no reason to worry about the library being written in Java as if it were written in Python instead, as we can see, nothing would really change.

One small difference is that methods that have a variable number of arguments will now need their arguments supplying as an array in Python, like with `ResultList`:
```python
list = ResultList(["Frequency", "Voltage", "Current"])
list.setUnits(["Hz", "V", "A"])
```