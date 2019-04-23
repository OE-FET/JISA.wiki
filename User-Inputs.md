![](https://i.imgur.com/Fz1q6NS.png)

# User Inputs
Obviously a large part of any GUI is the ability to accept user-input. In the context of an experiment, this will largely be in the form of experimental parameters to configure the experiment and file-select windows to specify where to save data to.

### Contents
1. [Basic Input using Dialogues](#basic-input-using-dialogues)
2. [Fields Element](#fields-element)
3. [Field Handles](#field-handles)
4. [Choice Boxes](#choice-boxes)
5. [Buttons](#buttons)
6. [Fields Methods Reference](#fields-reference)
6. [Field Handle Methods Reference](#field-reference)

## Basic Input using Dialogues
<p align="right"><a href="#user-inputs">Top ↑</a></p>

The most basic way of prompting the user for input is by use of the "input window" dialogue box. This can be called at any time (so long as the GUI thread is running) by use of:

**Java**
```java
String[] responses = GUI.inputWindow(title, header, message, name1, name2, ...);
```
**Kotlin**
```kotlin
val responses = GUI.inputWindow(title, header, message, name1, name2, ...)
```
**Python**
```python
responses = GUI.inputWindow(title, header, message, [name1, name2, ...])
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

## Fields Element
<p align="right"><a href="#user-inputs">Top ↑</a></p>

Whilst using the `GUI.inputWindow(...)` method is good if, for example, you are creating a simple "script-like" programme. However, when building a more cohesive GUI, having user-inputs that are persistent and/or configurable is a much better idea.

To do this, `JISA` provides the `Fields` class. This creates a window/element to which we can add fields such as text inputs, integer inputs, floating-point inputs, check-boxes, selection-boxes, file save inputs, file open inputs and buttons.

**Java**
```java
Fields fields = new Fields("Title");
fields.show();
```
**Kotlin**
```kotlin
val fields = Fields("Title")
fields.show()
```
**Python**
```python
fields = Fields("Title")
fields.show()
```
The above will create an empty window/element ready for inputs and buttons to be added.

![](https://i.imgur.com/9u3Ha81.png)

Now, we can add some types of fields:

**Java**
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
**Kotlin**
```kotlin
// Text input
val textField = fields.addTextField("Text Field")

// Whole-number input
val intField  = fields.addIntegerField("Integer Field")

// Double-precision floating-point (ie with a decimal point) input
val dblField  = fields.addDoubleField("Double Field")

// Check box: ticked = true, unticked = false
val checkBox  = fields.addCheckBox("Check Box")

// Choice/drop-down box with two options
val choiceBox = fields.addChoice("Choice", "Option 1", "Option 2")

// Input to select an already existing file to open
val openFile  = fields.addFileOpen("Open File")

// Input to select where to save a file to
val saveFile  = fields.addFileSave("Save File")
```
**Python**
```python
# Text input
textField = fields.addTextField("Text Field")

# Whole-number input
intField  = fields.addIntegerField("Integer Field")

# Double-precision floating-point (ie with a decimal point) input
dblField  = fields.addDoubleField("Double Field")

# Check box: ticked = true, unticked = false
checkBox  = fields.addCheckBox("Check Box")

# Choice/drop-down box with two options
choiceBox = fields.addChoice("Choice", "Option 1", "Option 2")

# Input to select an already existing file to open
openFile  = fields.addFileOpen("Open File")

# Input to select where to save a file to
saveFile  = fields.addFileSave("Save File")
```
If we look at our window now:

![](https://i.imgur.com/Fz1q6NS.png)

## Field Handles
<p align="right"><a href="#user-inputs">Top ↑</a></p>

As you may have noticed, each time we created a field it returned a `Field` object. This is a "generic" object type, as denoted by the `<...>`, ie `Field<String>` or `Field<Double>`. This essentially means that they "contain" different variables types. For example, `Field<String>` means it "contains" a `String` whereas `Field<Double>` "contains" a `double`. Obviously, for Kotlin and Python this isn't a concern since you don't have to explicitly declare the type of your variables.

These `Field` objects act as our "handle" on each input-field, allowing us to retrieve, set and watch for changes in the contents of each field.

To retrieve what a field currently holds, you can use the `get()` method:
```java
String text = textField.get();
double dbl  = dblField.get();

System.out.println(text);
System.out.println(dbl);
```
So, if the user has entered the following:

![](https://i.imgur.com/XZGTKpF.png)

Then our above code will output:
```
Bamboozlin all day long
1.567E-7
```

You can also set the value by use of `set(...)`:
```java
textField.set("New Value");
dblField.set(1.23e-6);
```
Resulting in:

![](https://i.imgur.com/jJJTJPo.png)

As mentioned, we can make `JISA` "watch" a field and do something every time it is changed by use of the `setOnChange(...)` method like so:

**Java**
```java
textField.setOnChange(() -> {
    System.out.printf("Field changed to: %s\n", textField.get());
});
```
**Kotlin**
```kotlin
textField.setOnChange {
    println("Field changed to: %s".format(textField.get()))
}
```
**Python**
```python
def onTextChange():
    print("Field changed to: %s" % textField.get())


textField.setOnChange(onTextChange)
```
Now, every time the value in the text field is changed, the new value will be output to the terminal. So if we start with a blank field and type in the word "Bob" the following will be output:
```
Field changed to: B
Field changed to: Bo
Field changed to: Bob
```
## Choice Boxes
<p align="right"><a href="#user-inputs">Top ↑</a></p>

Choice boxes are a slight exception in some ways. Firstly, the do not return the value of what is selected, but an integer representing which option is selected. For example, if we created the following choice box:

**Java**
```java
Field<Integer> choice = fields.addChoice("Choice", "Alice", "Bob", "Charlie");
```
**Kotlin**
```kotlin
val choice = fields.addChoice("Choice", "Alice", "Bob", "Charlie")
```
**Python**
```python
choice = fields.addChoice("Choice", ["Alice", "Bob", "Charlie"])
```
Then calling:
```java
int value = choice.get();
```
will return into `value`:
* 0 if the user has selected "Alice"
* 1 if the user has selected "Bob"
* 2 if the user has selected "Charlie"

The same applies to setting the value. If we were to run:
```java
choice.set(1);
```
The result would be:

![](https://i.imgur.com/7vdGYl5.png)

Similarly:
```java
choice.set(0) // Alice
choice.set(1) // Bob
choice.set(2) // Charlie
```
We can also change which options are displayed in the choice box at any time by using `editValues(...)` like so:

**Java and Kotlin**
```java
choice.editValues("Adam", "Beatrice", "Carmilla", "Dan");
```
**Python**
```python
choice.editValues(["Adam", "Beatrice", "Carmilla", "Dan"])
```

which will result in the options becoming:

![](https://i.imgur.com/FbDAtPV.png)

Notice that since the second option was selected before changing the values, the new second option is automatically chosen after changing.

You can disabled (grey-out) a field at any time by using:
```java
field.setDisabled(true);  // Disabled
field.setDisabled(false); // Enabled
```
doing this on a text field:
```java
Fields fields = new Fields("Title");  
  
Field<String> textField1 = fields.addTextField("Disabled");  
Field<String> textField2 = fields.addTextField("Enabled");  
  
textField1.setDisabled(true);  
textField2.setDisabled(false);  
  
fields.show();
```
results in:

![](https://i.imgur.com/qhViylb.png)

## Buttons
<p align="right"><a href="#user-inputs">Top ↑</a></p>

It is possible to add buttons to the bottom of a `Field` element by use of the `addButton(...)` method. If for our example `Fields` we now run:

**Java**
```java
fields.addButton("Apply", () -> {
    GUI.infoAlert("Input", "What you wrote", textField.get());
});
```
**Kotlin**
```kotlin
fields.addButton("Apply") {
    GUI.infoAlert("Input", "What you wrote", textField.get())
}
```
**Python**
```python
def onApply():
    GUI.infoAlert("Input", "What you wrote", textField.get())


fields.addButton("Apply", onApply)
```
Then we will get the following:

![](https://i.imgur.com/MLLFhDN.png)

Clicking on this new "Apply" button will now cause a dialogue to appear saying whatever we wrote in the "Text Field" like so:

![](https://i.imgur.com/Zucf8yB.png)

## Fields Reference
<p align="right"><a href="#user-inputs">Top ↑</a></p>

<table>
	<tr>
		<th>Method</th>
		<th>Description</th>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;String&gt; f = fields.addTextField(String name);</pre>
		</td>
		<td valign="middle">
			Creates an input-field for accepting text. Deals with values as strings.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;Integer&gt; f = fields.addIntegerField(String name);</pre>
		</td>
		<td valign="middle">
			Creates an input-field for accepting integer numbers. Deals with values as integers.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;Double&gt; f = fields.addDoubleField(String name);</pre>
		</td>
		<td valign="middle">
			Creates an input-field for accepting floating-points numbers (ie non-integer). Deals with values as doubles.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;Boolean&gt; f = fields.addCheckBox(String name);</pre>
		</td>
		<td valign="middle">
			Creates a check-box for yes/no, true/false input. Deals with values a booleans.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;Integer&gt; f = fields.addChoice(
    String name, 
    String... choices
);</pre>
		</td>
		<td valign="middle">
			Creates a choice box with the specified choices. Deals with values as integer indices representing the selected choice.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;String&gt; f = fields.addFileOpen(String name);</pre>
		</td>
		<td valign="middle">
			Creates a text-field with a browse button which will show a file-open dialogue to select an already existing file for opening. Deals with values (file-paths) as strings.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">Field&lt;String&gt; f = fields.addFileSave(String name);</pre>
		</td>
		<td valign="middle">
			Creates a text-field with a browse button which will show a file-save dialogue to select a file-path for writing to. Deals with values (file-paths) as strings.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">fields.addButton(
    String name,
    SRunnable onClick
);</pre>
		</td>
		<td valign="middle">
			Creates a clickable button that will perform the action specified by <code>onClick</code> when clicked.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">fields.addSeparator();</pre>
		</td>
		<td valign="middle">
			Adds a separating line after the last field that was added.
		</td>
	</tr>
</table>


## Field Reference
<p align="right"><a href="#user-inputs">Top ↑</a></p>

```java
Field<E> field = ...; // eg Field<String> or Field<Integer> etc
```

<table>
	<tr>
		<th>Method</th>
		<th>Description</th>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">E value = field.get();</pre>
		</td>
		<td valign="middle">
			Returns the value currently held by the field. The type, E, depends on what sort of field it is.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">field.set(E value);</pre>
		</td>
		<td valign="middle">
			Sets the value (value type depends on type of field) held and displayed by the field.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">field.setOnChange(SRunnable onChange);</pre>
		</td>
		<td valign="middle">
			Tells <code>JISA</code> to watch this field for changes and run the code inside <code>onChange</code> when it detects a change.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">field.setDisabled(boolean disabled);</pre>
		</td>
		<td valign="middle">
			Sets whether the field should be disabled to prevent user-editing or not (ie should it be greyed-out or not?).
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">boolean flag = field.isDisabled();</pre>
		</td>
		<td valign="middle">
			Returns whether the field is disabled or not.
		</td>
	</tr>
        <tr>
		<td valign="middle">
			<pre lang="java">field.editValues(String... values);</pre>
		</td>
		<td valign="middle">
			Changes the available choices for a choice box. Has no effect for other types of field.
		</td>
	</tr>
	<tr>
		<td valign="middle">
			<pre lang="java">boolean flag = field.isDisabled();</pre>
		</td>
		<td valign="middle">
			Returns whether the field is disabled or not.
		</td>
	</tr>
</table>