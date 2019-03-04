
# User Inputs
Obviously a large part of any GUI is the ability to accept user-input. In the context of an experiment, this will largely be in the form of experimental parameters to configure the experiment and file-select windows to specify where to save data to.

## Basic Input using Dialogues
The most basic way of prompting the user for input is by use of the "input window" dialogue box. This can be called at any time (so long as the GUI thread is running) by use of:
```java
String[] responses = GUI.inputWindow(title, header, message, name1, name2,...);
```
This will show a pop-up dialogue window with the specified title, header and message with a text-box for each field, specified by providing names for each box.

For example:
```java
String[] responses = GUI.inputWindow(
    "Hello", 
    "Greetings", 
    "Please enter your name, age and height",
    "Name",
    "Age",
    "Height"
);
```
will result in the following window showing:

![](https://i.imgur.com/YlaNZAs.png)

After typing into the boxes and pressing "OK", the method will return the user's responses as an array of strings in the order that the boxes were specified (in our case into the variable `responses`).
```java
System.out.printf("Your name is %s\n", responses[0]);
System.out.printf("Your age is %s\n", responses[1]);
System.out.printf("Your height is %s\n", responses[2]);
```

## More Flexible Input using Fields
Whilst using the `GUI.inputWindow(...)` method is good if, for example, you are creating a simple "script-like" programme. However, when building a more cohesive GUI, having user-inputs that are persistent and/or configurable is a much better idea.

To do this, `JISA` provides the `Fields` class. This creates a window/element to which we can add fields such as text inputs, integer inputs, floating-point inputs, check-boxes, selection-boxes, file save inputs, file open inputs and buttons.
```java
Fields fields = new Fields("Title");
fields.show();
```
The above will create an empty window/element ready for inputs and buttons to be added.
![](https://i.imgur.com/9u3Ha81.png)
Now, we can add some types of fields:
```java
// Text input
Field<String>  textField = fields.addTextField("Text Field");

// Whole-number input
Field<Integer> intField  = fields.addIntegerField("Integer Field");

// Double-precision floating-point (ie with a decimal point) input
Field<Double>  dblField  = fields.addDoubleField("Double Field");

// Check box: ticked = true, unticked = false
Field<Boolean> checkBox  = fields.addCheckBox("Check Box");

// Choice/drop-down box with two options
Field<Integer> choiceBox = fields.addChoice("Choice", "Option 1", "Option 2");

// Input to select an already existing file to open
Field<String>  openFile  = fields.addFileOpen("Open File");

// Input to select where to save a file to
Field<String>  saveFile  = fields.addFileSave("Save File");
```
If we look at our window now:

![](https://i.imgur.com/Fz1q6NS.png)

As you may have noticed, each time we created a field it returned a `Field` object. This is a "generic" object type, as denoted by the `<...>`, ie `Field<String>` or `Field<Double>`. This essentially means that they "contain" different variables types. For example, `Field<String>` means it "contains" a `String` whereas `Field<Double>` "contains" a `double`.

To retrieve what a field currently holds, you can use the `get()` method:
```java
String text = textField.get();
double dbl  = dblField.get();
```
You can also set the value by use of `set(...)`:
```java
textField.set("New Value");
dblField.set(1.23e-6);
```