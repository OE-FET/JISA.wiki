<p align="center"><img src="https://i.imgur.com/3v8FhZz.png"/></p>

# Using Kotlin

As mentioned, writing `JISA` in java allows for many different languages to be used. Kotlin is a relatively new language that is essentially a simplified form of Java. It still gets compiled down to java byte-code so it runs at similar speeds to Java (unlike Python).

If you're looking for something robust but at the same time quite simple, then this may be the language for you.

Kotlin programs are easy to create and look like this:

```kotlin
import JISA.GUI.*;

fun main() {

    println("This is the code that gets run when the program starts")

    val plot  = Plot("Title", "X", "Y")
    val table = Table("Title")
    val grid  = Grid("Title", plot, table)

    grid.addToolbarButton("Click Me!", ::clicked)
    grid.setExitOnClose(true)
    grid.show()

}

fun clicked() {

    GUI.infoAlert("You clicked the button. Well done.")

}
```

## Creating a Kotlin Program in IDEA

IDEA has Kotlin support built-in (since JetBrains are the people who originally designed the language). Start by creating a new project (`File` > `New` > `Project...`). Then select "Kotlin" on the left-hand side and make sure to select "Kotlin/JVM":

![](https://i.imgur.com/oDMekTG.png)

Then go ahead and create your project. As usual, you need to copy the `JISA.jar` file over into your project and add it as a library.

![](https://i.imgur.com/8xig1UE.png)

![](https://i.imgur.com/P79tTjd.png)

You can then create a Kotlin file by right-clickin on the `src` folder then selecting `New` > `Kotlin File/Class`

## Kotlin Basics

Kotlin is very similar to both Python and Java. Let's run over the basics.

### Methods/Functions and the Main Method

The first thing you should do is create your `main()` method. This is what will run when the program starts. To define a method ("function") you use the keyword `fun` (because it's fun) and put the code between curly braces: `{ ... }`, like so:

```kotlin
fun myFunction() {
    // Code goes here
}
```

As mentioned, we want to create `main() {...}`, so here's a simple "Hello World!" script:

```kotlin
fun main() {
    println("Hello World!")
}
```

When run, this program will output "Hello World!" to the terminal. Astounding.

### Variables

To declare a variable in Kotlin, you don't need to specify the type like in Java (although you can if you want to). You just need to use the `var` keyword like so:

```kotlin
fun main() {
    var myVariable    = 12
    var otherVariable = "This is a string!"
}
```

As mentioned, if you want to specify the type you do so like this:

```kotlin
var myVariable: Int       = 12
var otherVariable: String = "This is a string!"
```

If you declare a variable outside a function, then it becomes a global variable

```kotlin
var myVar1: Int    = 0
var myVar2: String = ""

fun main() {
    myVar1 = 16
    myVar2 = "Great!"
    output()
}

fun output() {
    print("myVar1 = ")
    println(myVar1)
    print("myVar2 = ")
    println(myVar2)
}
```

which will output to the terminal:

    myVar1 = 16
    myVar2 = Great!

Interestingly, when writing a String (ie text between two quote marks), you can directly insert variables using `$`. Let's see how this could work with our `output()` method:

```kotlin
fun output() {
    println("myVar1 = $myVar1")
    println("myVar2 = $myVar2")
}
```

The result is the same as before:

    myVar1 = 16
    myVar2 = Great!

but with much simplified syntax.

If you don't want to initialise a global variable straight away but later on in your program, use the `lateinit` keyword with typing:

```kotlin
lateinit var myVar1 : Int
lateinit var myVar2 : String

fun main() {
    myVar1 = 16
    myVar2 = "Great!"
}
```

If you variable isn't going to be re-assigned at any point, you can use `val` instead of `var` to tell the compiler that it's effectively constant like so:

```kotlin
val myValue = 5.0
```

### Objects and Imports

Objects are treated the same a variables. The main difference compared to Java is that you no-longer use the `new` keyword when instantiating an object (just like with Python):

```kotlin
val myObject = ClassName(arg1, arg2, arg3, ...)
```

When using a class, you need to import it just like in Java and Python, by use of an `import` statement at the top of your file like so:

```kotlin
import jisa.devices.K2450
import jisa.addresses.GPIBAddress
import jisa.Util

fun main() {

    val smu = K2450(GPIBAddress(0,20))
    smu.turnOn()
    smu.setVoltage(5.0)
    Util.sleep(500)
    val current = smu.getCurrent()
    smu.turnOff()
    println("A current of $current Amps flows under 5 Volts")

}
```

### Property Access

If an object has a pair of matching `set..` and `get...()` methods, for example: `setVoltage(...)` and `getVoltage(...)` or `setCurrent(...)` and `getCurrent(...)`, then Kotlin allows you to use them as if th object simply has a `voltage` or `current` property.

Consider the following code:

```kotlin
import jisa.addresses.*
import jisa.devices.*

fun main() {

    val smu = K2450(GPIBAddress(0,20))

    smu.setVoltage(5.0)

    val voltage = smu.getVoltage()
    val current = smu.getCurrent()

}
```

Instead we can write this in property access form:

```kotlin
import jisa.addresses.*
import jisa.devices.*

fun main() {

    val smu = K2450(GPIBAddress(0,20))

    smu.voltage = 5.0

    val voltage = smu.voltage
    val current = smu.current

}
```

This is certainly interesting.

## Using GUI Elements

Just like in Java and Python, we should set `setExitOnClose(true)` on our main window, so that the program terminates when it is closed and doesn't just keep running in the background:

```kotlin
import jisa.gui.*

fun main() {

    val plot  = Plot("Title", "X", "Y")
    val table = Table("Title")
    val grid  = Grid("Title", plot, table)

    // run function onClick() when button is clicked
    grid.addToolbarButton("Click Me!", ::onClick)

    grid.setExitOnClose(true)
    grid.show()

}

fun onClick() {
    GUI.infoAlert("Clicked", "Button Clicked", "You clicked the button. Well done.")
}
```

## Nifty things that are nifty

### Simplifying Structures

Kotlin has a lot of structures designed to simplify your code. For example, if you have an object:

```kotlin
val smu = K2450(GPIBAddress(0,20))
```

and you wish to call multiple methods on it in a row, you can use a `run { ... }` block like so:

```kotlin
smu.run {
    setVoltage(5.0)
    setVoltageRange(15.0)
    setCurrentLimit(50e-3)
    turnOn()
}
```

You can do this directly after instantiation by use of `apply { ... }` like so:

```kotlin
val grid = Grid("Name", 2).apply { setGrowth(false, false); }
```

### Lambda Expressions

Lambdas in Kotlin look similar to those in Java with one key difference, the `{ ... }` goes on the outside. For example, the following in Java:

```java
(arg1, arg2) -> { /* code here */ }
```

in Kotlin would be:

```kotlin
{ arg1, arg2 -> /* code here */ }
```

If you are specifying a lambda that takes only one argument you can simply refer to it as `it` without having to specify any arguments. For example, specifying a `Predicate` for filtering rows to plot from a `ResultTable`:

```kotlin
// Only plot rows where column 2 is greater than 5
plot.watchList(rTable, 0, 1, {it.get(2) > 5.0})
```

which is the same as:

```kotlin
// Only plot rows where column 2 is greater than 5
plot.watchList(rTable, 0, 1, {r -> r.get(2) > 5.0})
```

Also, if the last argument of a method call is a lambda, Kotlin lets you specify it outside the method brackets. For example:

```kotlin
grid.addToolbarButton("Click Me!", {
    println("Button clicked!")
    GUI.infoAlert("Clicked", "Button Clicked", "You clicked it!")
})
```c

can be written as:

```kotlin
grid.addToolbarButton("Click Me!") {
    println("Button clicked!")
    GUI.infoAlert("Clicked", "Button Clicked", "You clicked it!")
}
```

## Full Example using GUI Elements

```kotlin
import jisa.gui.*
import jisa.devices.*
import jisa.addresses.*
import jisa.experiment.*
import jisa.Util
import javafx.scene.paint.Color
import kotlin.system.exitProcess

// Try to connect to SMU
val smu = connect()

// Create results storage
val results = ResultList(
  Col("Voltage", "V"),
  Col("Current", "A")
)

// Create input fields
val params  = Fields("Parameters")
val minV    = params.addDoubleField("Start [V]")
val maxV    = params.addDoubleField("Stop [V]")
val numV    = params.addIntegerField("No. Steps")

// Create plot
val plot    = Plot("Plot of Results", "Voltage [V]", "Current [A]")

// Grid everything together in the main window
val grid    = Grid("Sweep Program", params, plot)

fun connect() : SMU {

    // Try to connect to the SMU, if it fails show an error message then quit
    try {

        return K2600B(TCPIPAddress("192.168.0.5"))

    } catch (e : Exception) {

        GUI.errorAlert("Connection Error", e.message)
        exitProcess(0)

    }

}

fun main() {

    // Make the plot follow the results
    plot.watchList(results, 0, 1, "Sweep", Color.RED)

    // Run doMeasurement() when button is clicked
    grid.addToolbarButton("Start", ::doMeasurement)

    // Make program exit when main window is closed
    grid.setExitOnClose(true)

    // Show the main window
    grid.show()

}

fun doMeasurement() {

    smu.turnOff()

    val voltages = Util.makeLinearArray(minV.get(), maxV.get(), numV.get())

    // Make sure we start at the first voltage value
    smu.setVoltage(voltages[0])
    smu.turnOn()

    for (v in voltages) {

        smu.setVoltage(v)
        Util.sleep(500)
        results.addData(smu.getVoltage(), smu.getCurrent())

    }

    // Turn off now we're done
    smu.turnOff()
}
```

Running this script gives:

![](https://i.imgur.com/v7Jz9Kd.png)

which after entering in some parameters and pressing "Start" gives us:

![](https://i.imgur.com/lvgh7vn.png)
