# Set-Up Guide
This page is to show you how to set-up the necessary tools to be able to start making your own `JISA` applications in Java.

## 1. Getting Java
The first thing to do is to download the Java Development Kit (JDK). How you do this will depend on your operating system.

(Note that by downloading anything from Oracle you agree to their [license agreement](http://www.oracle.com/technetwork/java/javase/terms/license/index.html).)

### 1.1 Windows
For Windows users the easiest option is to download and install Oracle's version:

[http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-windows-x64.exe](http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-windows-x64.exe)

just go through the installer with all the default options and you should be fine.

### 1.2 MacOS
Mac users will probably also find that using Oracle's verion is easiest:

http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-macosx-x64.dmg

### 1.3 Linux
Linux users will either have a JDK installed already (for example, this is the case on Fedora installations), or will simply need to install it via their package manager. If you are using openJDK instead of Oracle's JDK (most likely the case on linux) then make sure to remember to install `openjfx` as well (otherwise the GUI stuff won't work).

**For Ubuntu/Ubuntu-Based Users**:
```
sudo apt install openjdk-8-jdk openjfx
```

## 2. Development Environment
The next thing to install is software designed for writing Java code. Technically, all you actually need is a text-editor like notepad, but using a full IDE like IntelliJ IDEA, Eclipse or NetBeans will make life a lot easier for you.

I would recommend IDEA. It's completely free and open-source and can be downloaded from here:

https://www.jetbrains.com/idea/download/

(Make sure to download the "Community Edition")

The set-up should be straight forward, just use the default options whenever it asks you for anything.

## 3. Project Template
The final part of the set-up is to acquire the project template from here:

https://github.com/OE-FET/JISA/raw/master/Experiment.zip

When it has downloaded, you will need to find the template folder for IDEA and copy `Experiment.zip` into it. 

**Windows**
```
C:\Users\yourUsername\.IdeaICxxxx.x\config\projectTemplates
```
where `xxxx.x` are numbers (that change depending on the version of IDEA you have installed)

**Linux/Mac**
```
~/.IdeaICxxxx.x/config/projectTemplates
```
(where `~` is your home directory)

## 4. Create and Go!

Now everything is set-up so you can start IDEA. Upon doing so you'll be greeted with a welcome window. On it click "Create New Project":
![](https://i.imgur.com/fvBfb56.png)

Then when it asks what sort of project you want, go to "User Defined", then select "Experiment" the press "Next":

![](https://i.imgur.com/nfEP2QN.png)

Then name your project whatever you want and press "Finish". You can test that it has worked by pressing the "play" button on the top toolbar.

![](https://i.imgur.com/5JXNPZa.png)

If it's working you should get an "error" window saying that you haven't written any code. 

![](https://i.imgur.com/SNUlsMp.png)

This is caused by the line of code in `run()` that says:
```Java
GUI.error("No Code", "No Code!", "You haven't written any code!");
```

Simply replace this code with your own and you're good to go!