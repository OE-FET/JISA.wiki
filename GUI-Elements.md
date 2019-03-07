
# GUI Elements
To make cohesive user-interfaces with minimal effort, `JISA` provides several graphical "blocks" that you can combine to create graphical user interfaces without having to build them from scratch yourself. These are called "elements" and include plots, tables, user-input fields, toolbars, grids and tabs. These all derive from the `JFXWindow` class thus they all share some common basic functionality.

This page serves as a guide on this shared functionality including window control (opening, closing, maximising etc), creating layouts and defining what happens when the user closes a window.

### Contents
1. [Opening and Closing Windows](#opening-and-closing-windows)
2. [Extra Window Features](#extra-window-features)
3. [Containers](#containers)

## Opening and Closing Windows
<p align="right"><a href="#gui-elements">Top ↑</a></p>

All GUI elements can be shown separately in their own window. After creating such an element, for example a `Table`, we can make it show-up in its own window by use of `show()` like so:
```java
Table window = new Table("Title");
window.show();
```
This results in

![](https://i.imgur.com/rOFYYrs.png)

You can then make it close by use of:
```java
window.close();
```
or just to quickly hide it (it closes the window but keeps it in memory):
```java
window.hide();
```

## Extra Window Features
<p align="right"><a href="#gui-elements">Top ↑</a></p>

Sometimes, you may wish for your window to maximise, to do this you can use the `setMaximised(...)` method like so:
```java
window.setMaximised(true);  // This will make the window maximised
window.setMaximised(false); // This will un-maximise the window
```
Aditionally, if a window is the "main" window then you might want it to terminate the program if closed. To set this use `setExitOnClose(...)` like so:
```java
window.setExitOnClose(true);  // Terminates execution when window is closed
window.setExitOnClose(false); // Does not terminate when closed
```

## Containers
<p align="right"><a href="#gui-elements">Top ↑</a></p>

Some GUI elements act as "containers". That is they exist to hold other GUI elements together in a single window. These elements implement the `Container` interface as well as being subclasses of `JFXWindow`, so they provide all the same common functionality as any other GUI element, but with some additions.

To look at this, let's start by creating an example:
```java
Plot  plot      = new Plot("My Plot", "X", "Y");
Table table     = new Table("My Table");

// Grid is a "container" that displays elements in a grid
Grid  container = new Grid("My Grid");
```
So we now have a `Plot` element and a `Table` element as well as our container, which is a `Grid` in this case.

We can add elements, one at a time, to a container by use of `add(...)` like so:
```java
container.add(plot);
container.add(table);
```
alternatively you can add multiple elements at once by use of `addAll(...)`:
```java
container.addAll(plot, table);
```
Either way, when we show call `show()` on the container:
```java
container.show();
```
we get this:

![](https://i.imgur.com/oTjgbfC.png)

You can also remove an element from a container by specifying the element like so:
```java
container.remove(elementToRemove);
```
or multiple elements like this:
```java
container.removeAll(elementToRemove1, elementToRemove2, elementToRemove3); // etc
```
You can also remove all elements by use of:
```java
container.clear();
```
