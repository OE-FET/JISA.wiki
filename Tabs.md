![](https://i.imgur.com/j0fJBYd.png)

# Tabs

Being able to split your user interface up into different sections is often advantageous. `JISA` allows you to do this by use of the `Tabs` container. Each element added to a `Tabs` is added as its own tabbed page.

### Contents

1. [Tabs](#tabs)
      1. [Contents](#contents)
   1. [Creating a Tabs Element](#creating-a-tabs-element)
   2. [Creating and Managing Tabs](#creating-and-managing-tabs)

## Creating a Tabs Element

<p align="right"><a href="#tabs">Top ↑</a></p>

To create a `Tabs` element, simply instantiate a `Tabs` object:

**Java**

``` java
Tabs tabs = new Tabs("Title");
```

**Python**

``` python
tabs = Tabs("Title")
```

This can then be shown, as with all GUI elements, as a window by use of:

``` java
tabs.show();
```

Often, this element is used as the parent of all other GUI elements in a program, thus making it the main window. Therefore, it is often the case that you will want to specify:

``` java
tabs.setExitOnClose(true);
```

## Creating and Managing Tabs

<p align="right"><a href="#tabs">Top ↑</a></p>

To add an element as a tab to a `Tabs` object, you simply use the `add(...)` and/or `addAll(...)` methods as described by `Container` :

**Java**

``` java
Plot  plot1  = new Plot("Plot 1", "X", "Y");
Plot  plot2  = new Plot("Plot 2", "X", "Y");
Table table1 = new Table("Table 1");
Table table2 = new Table("Table 2");

Grid page1 = new Grid("Page 1", plot1, plot2);
Grid page2 = new Grid("Page 2", table1, table2);
Tabs main  = new Tabs("Main Window");

main.add(page1);
main.add(page2);
// == or ==
main.addAll(page1, page2);

main.show();
```

**Python**

``` python
plot1  = Plot("Plot 1", "X", "Y")
plot2  = Plot("Plot 2", "X", "Y")
table1 = Table("Table 1")
table2 = Table("Table 2")

page1 = Grid("Page 1", [plot1, plot2])
page2 = Grid("Page 2", [table1, table2])
main  = Tabs("Main Window")

main.add(page1)
main.add(page2)
# == or ==
main.addAll([page1, page2])

main.show()
```

You can also specify tabs to add when instantiating the `Tabs` object like so:

**Java**

``` java
Plot  plot1  = new Plot("Plot 1", "X", "Y");
Plot  plot2  = new Plot("Plot 2", "X", "Y");
Table table1 = new Table("Table 1");
Table table2 = new Table("Table 2");

Grid page1 = new Grid("Page 1", plot1, plot2);
Grid page2 = new Grid("Page 2", table1, table2);
Tabs main  = new Tabs("Main Window", page1, page2);

main.show();
```

**Python**

``` python
plot1  = Plot("Plot 1", "X", "Y")
plot2  = Plot("Plot 2", "X", "Y")
table1 = Table("Table 1")
table2 = Table("Table 2")

page1 = Grid("Page 1", [plot1, plot2])
page2 = Grid("Page 2", [table1, table2])
main  = Tabs("Main Window", [page1, page2])

main.show()
```

Whatever the case, the result will be:

"Page 1":

![](https://i.imgur.com/j0fJBYd.png)

"Page 2":

![](https://i.imgur.com/iAJYvhe.png)

You can also switch to a given tab programmatically by use of `select(...)` like so:

``` java
// Select first tab
tabs.select(0);

// Select fourth tab
tabs.select(3);
```

