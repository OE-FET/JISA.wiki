![](https://i.imgur.com/Ge2xZ6s.png)

# Tables
One of the most obvious ways to display data is in the form of a table. `JISA` provides the means of doing this in a GUI in the form of the `Table` GUI element.
### Contents
1. [Creating a Table](#creating-a-table)
2. [Adding Data to a Table](#adding-data-to-a-table)
3. [Full Example](#full-example)
## Creating a Table
<p align="right"><a href="#tables">Top ↑</a></p>

To create a `Table` element you need simply instantiate a `Table` object:

**Java**
```java
Table table = new Table("Title");
```

**Python**
```python
table = Table("Title");
```
If you were to show this table element now:
```java
table.show();
```
you will see a blank box:

![](https://i.imgur.com/2VPtWeT.png)

this is because the table has no contents

## Adding Data to a Table
<p align="right"><a href="#tables">Top ↑</a></p>

The `Table` element is designed to display the contents of a `ResultTable` object. Thus, after creating a table you can make it show this data by use of:
```java
ResultTable results = new ResultList("Voltage", "Current");
table.watchList(results);
```
or by specifying the `ResultTable` upon instantiation like so:

**Java**
```java
ResultTable results = new ResultList("Voltage", "Current");
Table       table   = new Table("Title", results);
```
**Python**
```python
results = ResultList(["Voltage", "Current"])
table   = Table("Title", results)
```
this will result in the table's columns now being visible:

![](https://i.imgur.com/2oSzAhg.png)

Now the `Table` will show the live contents of the `ResultTable` object, automatically updating every time new data is added.

For example:

**Java**
```java
ResultTable data  = new ResultList("X", "Y");
Table       table = new Table("Example", data);

table.show();

for (double x : Util.makeLinearArray(0,10,11)) {
    data.addData(x, 10.0*x);
}
```
**Python**
```python
data  = ResultList(["X", "Y"])
table = Table("Example", data)

table.show()

for x in Util.makeLinearArray(0,10,11):
    data.addData([x, 10.0*x])

```
will result in:

![](https://i.imgur.com/cSMGMan.png)

## Full Example
<p align="right"><a href="#tables">Top ↑</a></p>

**Java**
```java
import JISA.GUI.GUI;
import JISA.GUI.Table;
import JISA.Experiment.ResultList;
import JISA.Addresses.USBAddress;
import JISA.Devices.K2450;
import JISA.Util;

public class Main {

    public static void main(String[] args) {

        GUI.startGUI();

        ResultList results = new ResultList(
            "Voltage", 
            "Current", 
            "Power", 
            "Resistance"
        );
        
        results.setUnits("V", "A", "W", "Ohm");
 
        Table table = new Table("Results", results);
        table.setExitOnClose(true);
        table.show();

		K2450 smu;
        try {
            smu = new K2450(new USBAddress(0x05E6, 0x2450, "57463"));
        } catch (Exception e) {
            GUI.errorAlert("Error", "Connection Error", e.getMessage());
            System.exit(0);
        }

        smu.turnOn();
        
        for (double v : Util.makeLinearArray(0,60,61)) {
            smu.setVoltage(v);
            Util.sleep(500);
            results.addData(
                smu.getVoltage(),
                smu.getCurrent(),
                smu.getVoltage() * smu.getCurrent(),
                smu.getVoltage() / smu.getCurrent()
            );
        }
        
        smu.turnOff();

    }

}
```
**Python**
```python
from JISA.GUI import GUI
GUI.startGUI()

from JISA.GUI        import Table
from JISA.Experiment import ResultList
from JISA.Addresses  import USBAddress
from JISA.Devices    import K2450
from JISA            import Util
from java.lang       import Exception

def main():
    
    results = ResultList([
        "Voltage", 
        "Current", 
        "Power", 
        "Resistance"
    ])
    
    results.setUnits(["V", "A", "W", "Ohm"])

    table = Table("Results", results)
    table.setExitOnClose(True)
    table.show()

    try:
        smu = K2450(USBAddress(0x05E6, 0x2450, "57463"))
    except Exception as e:
        GUI.errorAlert("Error", "Connection Error", e.getMessage())
        quit()
    
    smu.turnOn()

    for v in Util.makeLinearArray(0,60,61):
        smu.setVoltage(v)
        Util.sleep(500)
        results.addData([
            smu.getVoltage(),
            smu.getCurrent(),
            smu.getVoltage() * smu.getCurrent(),
            smu.getVoltage() / smu.getCurrent()
        ])
    
    smu.turnOff()

main()
```

Which results in the following:

![](https://i.imgur.com/Ge2xZ6s.png)