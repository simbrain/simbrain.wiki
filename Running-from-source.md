## Summary ## 

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK", (2) git and related tools, and (3) an IDE, preferably intellij.  Once you have these programs installed, you can create a new project in intellij.

## JDK ##

Download and install the latest JDK for your computer following instructions [here](http://java.sun.com/javase/downloads/index.jsp)

## Git and Github ##

For most simple tasks you can just use github desktop: https://desktop.github.com/

## Getting the Code ##

* First, make this make sure you have an account on http://github.com
* Go to the main Simbrain page. https://github.com/simbrain/simbrain. 
* From there are two choices.  
1. If you just want to play with the code and don't plan on submitting pull requests, simply clone the main repository.  To do this, you can use GithubDesktop, or open your command line terminal and enter
   ```
   git clone https://github.com/simbrain/simbrain.git
   ```
1. If you plan to make changes and submit pull requests, create a fork and clone that.
   -  Click the `fork` button on the top right. This creates a copy of the Simbrain repository in your personal account
   -  Go to your newly forked personal copy of Simbrain at `https://github.com/YOUR_NAME/simbrain`, where YOUR_NAME is your github account name
   -  Click on the `Clone or download` button and copy the URL that is shown, or click on the "copy" icon on the right of URL.
   -  Open up a command line window, navigate to where you would like to put the Simbrain code, and clone the repository using `git clone` and the URL, which you should be able to paste in, i.e: `git clone PASTED-URL`

# Introduction #

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We have moved mostly towards IntelliJ and thus we have no up-to-date information on using Eclipse, Netbeans, or other IDEs, though in each case the process will be similar.  

Note that these instructions assume you have installed java, a build tool, and githubdesktop (or git), and downloaded the source code as described [[here | Running-from-source]]. 

Information on checkstyle (which we use to ensure proper code formatting) and log4j (for custom logging) is at the bottom of the page. This is only pertinent if you plan to contribute to Simbrain development.

## IntelliJ Configuration ##

First, install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The community edition is free.

Configuration is slightly different for Simbrain 3.x and 4.x.   Also note: you should not switch between Simbrain 3 and 4 in one project (too many headaches). If you plan to use both, make a separate Intellij project for each one.  

Before you start, be aware of where you cloned your Simbrain repository.  

### Configuration for Simbrain 3

* Select `Import Project`
* Select the Simbrain directory on your machine.
* Select `Create project from existing sources` 
* Click through the defaults.  For SDK choose 1.8 or higher
* To run for the first time go to `Run > Run... > Edit Configurations, + button, select Application`, and enter `Splasher` as the main class and it should find org.simbrain.workspace.gui.Splasher.  Select that.  

### Configuration for Simbrain 4

* Before you start, be sure you have selected the `Simbrain4` branch 
* In Intellij, select `Import Project` 
* Select the Simbrain directory
* Select `Import from external model` and click `gradle`.
* Click through the defaults. 
* To run Simbrain, there are two options
1. Click on the `gradle` (elephant) icon on the right, and select `simbrain > tasks > application > run`
1. Create an Intellij run task.  To do this 
    - Go to the `Run` menu and select `Edit Configurations...`
    - Click `+` and select `Application` 
    - In `Use classpath of module` select `simbrain.main`
    - In `Main class` start to type `Splasher` and it should find org.simbrain.workspace.gui.Splasher.  Select that.  

## Build Tools ## 

Build tools are used to run Simbrain from source, and are also used by the IDE. For Simbrain 3.x the build tool we use is ant. For Simbrain 4.x it is gradle.  

Information on installing ant is [here](https://ant.apache.org/)

Information on installing gradle is [here](https://gradle.org/)

You can run Simbrain directly using these tools. To do so, open up a command line terminal, go to the directory where you installed it, and enter

```
ant run
```
or
```
gradle run
```


