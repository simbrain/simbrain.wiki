# Introduction #

This page is for those who want to contribute to Simbrain development. Notes for Eclipse and Intellij users are below.   You will also need to use checkstyle, a program we use to ensure code consistency.    Of course, you will also need to contact an administrator to become a project member  before you can commit changes.

## Intellij Configuration ##

* Import Project
* Choose local copy of Simbrain directory
* Select "Create project from existing sources"
* Click through the defaults
* Once the project has been created, in `File > Project Structure...`, be sure to check the appropriate java versions (currently 1.7, but 1.8 soon)
* To run for the first time go to Run > Run... > Edit Configurations, select Application, click the plus sig, and select Splasher as the main class. 

## Install Intellij Checkstyle

* Click 'Intellij IDEA' > Preferences and then select 'Plugin' on the left side bar.
* Click on 'Browse Repositories' and type Checkstyle 
* A button appears that lets you install the 'Checkstyle-IDEA' plugin and restart.
* Open the Preferences window and click on 'Other Settings' > Checkstyle on the left side bar. 
* Select 'Use local Checkstyle file' button and browse to 'etc/checkstyle.xml' and click OK. 
* Enter 'Simbrain Checkstyle' as a description and click Next 
* Also see https://github.com/jshiell/checkstyle-idea and https://www.jetbrains.com/idea/help/accessing-inspection-settings.html

## Eclipse Compile Error Note ##

For some reason OSCWorld and 3dWorld are sometimes added to a new Simbrain project in an incorrect state.   To fix this go to Project > Properties > Source and remove everything but simbrain/src; also make sure that the "Excluded list" in the drop-down menu is empty.

## Checkstyle ##

### Install eclipse checkstyle ###

From eclipse click on Help > Install New Software...

Next click on the  Add button and enter "http://eclipse-cs.sourceforge.net/update" in the "Location" text field.  Enter a name for the configuration such as "Checkstyle"

Click OK and then put a check mark next to the entry http://eclipse-cs.sourceforge.net/update in the list and click Install.

After Eclipse has finished checking the program for requirements and dependancies, click Next, accept the license agreement and click Finish.

Finally, restart eclipse when prompted to do so by clicking Yes in the dialog box.

### Configure eclipse checkstyle ###

Right click on the Simbrain project in the package explorer, select Properties, and click on Checkstyle

Select the `Local Check Configurations` tab, and click on New.

Select `External Configuration File` from the drop down menu.

Enter a name for the configuration such as "Simbrain Checkstyle"

Click on Browse and locate the  Simbrain\_Root/etc/checkstyle.xml file and click OK.

Click on OK and then select Main and select the configuration file that was just imported (e.g. "Simbrain Checkstyle - (Local)") 

Finally click the check box labeled Checkstyle active for this project to activate checkstyle and click OK to accept the settings. Eclipse will now ask to rebuild the project, click OK and any outstanding checkstyle errors will now be displayed.

### Other Checkstyle in Eclipse Notes ###

One quick way to fix checkstyle formatting  errors is to invoke the format command.

This still does not solve trailing whitespace problems, and in fact adds some trailing whitespace that checkstyle will complain about.  A quick way to fix this is by adding a key binding so that control-R calls the eclipse command "Remove Trailing Whitespace".  Here are the steps:

  1. Eclipse (Or Window) > Preferences > General > Keys > "Remove Trailing WhiteSpace"
  1. In binding click "control R".
  1. Click OK

With these two steps you can easily clear up a lot of checkstyle errors quickly, by doing invoking the format command (control-shift-F) then remove trailing white space (control-R).

Note that since our checkstyle requires spaces, this may have to be changed in older versions of  Eclipse.  Here's an entry on how to do it:

http://blog.dotkam.com/2007/03/21/changing-tabs-to-spaces-in-eclipse/

Note that although we have allowMissingPropertyJavadoc	set to true (so that getters and setters don't need javadocs), that eclipse has its own warning system that must be disabled.  See "Java Compiler Javadoc Preferences"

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