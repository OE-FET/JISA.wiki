# Making Large Control Programs

If you are intending on making a full-on control program for a set-up, it is often helpful to stick to some guide-lines in terms of what it should contains and how it's laid-out.

On this page we shall cover these concepts along with an example program which we will write in Kotlin.

## Extending GUI Classes

The first thing to understand is the idea of extending the existing GUI classes to create our own, custom, GUI elements. In-particular by using the container classes like `Grid` and `Tabs`. In essence this will let you create a window/tab and have it completely defined within its own class thus breaking up your code into manageable chunks.

For example, if we wanted a window that contains a set of elements in a `Grid`, then we could extend the `Grid` class like so:

```kotlin
class MyGrid : Grid("My Grid", 2) {

}
```

In this example, the class `MyGrid` will be a `Grid` titled "My Grid" with 2 columns. That is if we were now to create a `MyGrid` object and call `show()` on it:

```kotlin
val myGrid = MyGrid()
myGrid.show()
```
we would get a blank window titled "My Grid", just as if we have created a grid with that name and shown it:

```kotlin
val myGrid = Grid("My Grid", 2)
myGrid.show()
```

You can then store elements as class variables and then add them to the grid when it is created inside an `init { }` block like so:

```kotlin
class MyGrid : Grid("My Grid", 2) {

  val plot  = Plot("Plot of Results", "X", "Y")
  val table = Table("Table of Results")

  init {
    addAll(plot, table)
  }

}
```

Now, `MyGrid` objects will be a `Grid` containing a `Table` and `Plot`. Basically we have created a new GUI element by combining the standard ones.

## Main Window

When creating a control program, you will typically want everything to be contained within a single window. You will then most likely want everything to be sectioned into tabs like with a `Tabs` element. Therefore, it is usually a good idea to start by creating a `MainWindow` class that extends `Tabs` and then creating new classes that extend `Grid` for each page you wish to add to the `Tabs`.

```kotlin
class MainWindow : Tabs("My Experiment") {

  val connections = Connections(this)
  val configs     = Configs(this)
  val experiment  = Experiment(this)
  val results     = Results(this)

  init {

    addAll(connections, configs, experiment, results)
    setMaximised(true)
    setExitOnClose(true)

  }

}
```
