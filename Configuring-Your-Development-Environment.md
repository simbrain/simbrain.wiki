# Introduction #

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We have moved mostly towards IntelliJ and thus we have no up-to-date information on using Eclipse, Netbeans, or other IDEs, though in each case the process will be similar.  

Note that these instructions assume you have installed java, a build tool, and githubdesktop (or git), and downloaded the source code as described [[here | Running-from-source]]. 

Information on checkstyle (which we use to ensure proper code formatting) and log4j (for custom logging) is at the bottom of the page. This is only pertinent if you plan to contribute to Simbrain development.

## IntelliJ Configuration ##

Assuming you have installed [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) (the community edition is free), here are the steps to create your Simbrain project. 

(If you are using Simbrain 4, be sure to switch to the Simbrain 4 branch (`git checkout Simbrain_4`) *before* you follow these steps.)

* Select `Import Project`
* Select Simbrain directory (forked and cloned from github as described [[here | Running-from-source]]).
* Select `Create project from existing sources` 
  * For Simbrain 4 use `Import from existing model` and select gradle.
* Click through the defaults.  For SDK choose 1.8 or higher
  * For Simbrain 4 use 1.9 or higher
* To run for the first time go to `Run > Run... > Edit Configurations, + button, select Application`, and enter `Splasher` as the main class and it should find org.simbrain.workspace.gui.Splasher.  Select that.  
* If necessary select "simbrain" in `classpath of module`.


***
The information above is enough to run Simbrain from an IDE and develop scripts. If you plan to contribute to Simbrain development, keep reading...
***

## Intellij Checkstyle

* Click 'Intellij IDEA' > Preferences and then select 'Plugin' on the left side bar.
* Click on 'Browse Repositories' and type Checkstyle 
* A button appears that lets you install the 'Checkstyle-IDEA' plugin and restart.
* Open the Preferences window and click on 'Other Settings' > Checkstyle on the left side bar. 
* Select 'Use local Checkstyle file' button and browse to 'etc/checkstyle.xml' and click OK. 
* Enter 'Simbrain Checkstyle' as a description and click Next 
* Also see https://github.com/jshiell/checkstyle-idea and https://www.jetbrains.com/idea/help/accessing-inspection-settings.html

You should now be able to run Simbrain using the "Play" button.


## Log4J ##

### Get Log4j on the classpath ###

The log4j properties file has to be on the classpath when you run Simbrain.

In eclipse, click on the "Run" menu then go to "Run Configurations."   Then 

  1. Click on the "Classpath" tab
  1. Select the "user entries" icon
  1. Click on the "Advanced" button
  1. Select "Add Folders"
  1. Select the "etc" folder within the project directory.
  1. Click "OK" then "Apply" and run the project.

### Configure log4j file ###

The log4j file  ({Simbrain}/etc/log4j.properties) can now be configured to show as much debug information as you like.  For more on log4j property file configuration see http://logging.apache.org/log4j/1.2/manual.html and http://jessehu.wordpress.com/2009/11/17/log4j-levels-all-trace-debug-info-warn-error-fatal-off/

By default logging is turned off in the properties file.  To see a bunch of debug information you can, for example, change this line

```
log4j.logger.org.simbrain=INFO
```

to

```
log4j.logger.org.simbrain=DEBUG
```