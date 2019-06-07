![](https://i.imgur.com/3VjgVNc.png)

# GUI Elements
To make cohesive user-interfaces with minimal effort, `JISA` provides several graphical "blocks" that you can combine to create graphical user interfaces without having to build them from scratch yourself. These are called "elements" and include plots, tables, user-input fields, toolbars, grids and tabs. These all derive from the `JFXWindow` class thus they all share some common basic functionality.

This page serves as a guide on this shared functionality including window control (opening, closing, maximising etc), creating layouts and defining what happens when the user closes a window.

### Contents
1. [Opening and Closing Windows](#opening-and-closing-windows)
2. [Extra Window Features](#extra-window-features)
3. [Containers](#containers)
4. [JFXWindow/Element Method Reference](#jfxwindowelement-reference)
5. [Container Method Reference](#container-reference)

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
## JFXWindow/Element Reference
<p align="right"><a href="#gui-elements">Top ↑</a></p>

<table>
	<tr>
		<th>Method</th>
		<th>Description</th>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">window.show();</pre></td>
		<td valign="middle">Makes the GUI element show itself in its own window.</td>
	</tr>
		<tr>
		<td valign="middle"><pre lang="java">window.hide();</pre></td>
		<td valign="middle">Make the open window close whilst remaining active in memory.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">window.close();</pre></td>
		<td valign="middle">Makes the GUI element close and remove itself from memory.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">window.setMaximised(boolean max);</pre></td>
		<td valign="middle">Sets whether the window is maximised or not.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">window.close();</pre></td>
		<td valign="middle">Makes the GUI element close and remove itself from memory.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">window.setExitOnClose(boolean exit);</pre></td>
		<td valign="middle">Sets whether the program should terminate when this window is closed.</td>
	</tr>
</table>

## Container Reference
<p align="right"><a href="#gui-elements">Top ↑</a></p>

<table>
	<tr>
		<th>Method</th>
		<th>Description</th>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.add(Element e);</pre></td>
		<td valign="middle">Adds the specified GUI element to the container.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.addAll(Element... e);</pre></td>
		<td valign="middle">Adds all the specified GUI elements to the container in order.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.addAll(Collection&lt;Element&gt; e);</pre></td>
		<td valign="middle">Adds all the GUI elements in the collection to the container.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.remove(Element e);</pre></td>
		<td valign="middle">Removes the specified element from the container (if it is present).</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.removeAll(Element... e);</pre></td>
		<td valign="middle">Removes all the specified elements from the container (if present).</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.removeAll(Collection&lt;Element&gt; e);</pre></td>
		<td valign="middle">Removes all the elements in the collection from the container (if present).</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">container.clear();</pre></td>
		<td valign="middle">Removes all elements from the container.</td>
	</tr>
	<tr>
		<td valign="middle"><pre lang="java">List&lt;Element&gt; list = container.getElements();</pre></td>
		<td valign="middle">Returns a list of all elements in the container. Changes to this list do <b>not</b> propagate back to the container.</td>
	</tr>
</table>
