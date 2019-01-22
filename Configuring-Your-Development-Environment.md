# Introduction #

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We have moved mostly towards IntelliJ and thus we have no up-to-date information on using Eclipse, Netbeans, or other IDEs, though in each case the process will be similar.  

Note that these instructions assume you have installed java, a build tool, and githubdesktop (or git), and downloaded the source code as described [[here | Running-from-source]]. 

Information on checkstyle (which we use to ensure proper code formatting) and log4j (for custom logging) is at the bottom of the page. This is only pertinent if you plan to contribute to Simbrain development.

## IntelliJ Configuration ##

First, install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The community edition is free.

Configuration is slightly different for Simbrain 3.x and 4.x.   Also note: you should not switch between Simbrain 3 and 4 in one project (too many headaches). If you plan to use both, make a separate Intellij project for each one.  

### Configuration for Simbrain 3

* Select `Import Project`
* Select Simbrain directory (forked and cloned from github as described [[here | Running-from-source]]).
* Select `Create project from existing sources` 
* Click through the defaults.  For SDK choose 1.8 or higher
* To run for the first time go to `Run > Run... > Edit Configurations, + button, select Application`, and enter `Splasher` as the main class and it should find org.simbrain.workspace.gui.Splasher.  Select that.  

### Configuration for Simbrain 4

* Before you start, select Simbrain 4 in the `Current Branch` tab of GithubDesktop.
* Select `Import Project`
* Select Simbrain directory (forked and cloned from github as described [[here | Running-from-source]]).
* Select `Import from existing model` and click `gradle`.
* Click through the defaults.  For SDK choose 1.9 or higher
* To run for the first time go to `Run > Run... > Edit Configurations, + button, select Application`, and enter `Splasher` as the main class and it should find org.simbrain.workspace.gui.Splasher.  Select that.  
* You can also open the `gradle` tab on the right and select `application` from the dropdown menu and click on the `run` task
* If necessary select "simbrain" in `classpath of module`.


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