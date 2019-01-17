# Introduction #

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We have moved mostly towards IntelliJ and thus we have no up-to-date information on using Eclipse, Netbeans, or other IDEs, though in each case the process will be similar.   If you plan to contribute to development you will need checkstyle installed. 

Note that these instructions assume you have installed java and git and downloaded the source code as described [[here | Running-from-source]]. 

## IntelliJ Configuration ##

Assuming you have installed [IntelliJ IDEA](https://www.jetbrains.com/idea/), here are the steps to create your Simbrain project. 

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
## Eclipse checkstyle

* From eclipse click on Help > Install New Software...
* Click the add button and enter "http://eclipse-cs.sourceforge.net/update" in the "Location" text field.  Enter a name for the configuration such as "Checkstyle"
* Click OK and then put a check mark next to the entry http://eclipse-cs.sourceforge.net/update in the list and click Install.
* After Eclipse has finished checking the program for requirements and dependancies, click Next, accept the license agreement and click Finish.
* Restart eclipse when prompted to do so by clicking Yes in the dialog box.

Now configure checkstyle:

* Right click on the Simbrain project in the package explorer, select Properties, and click on Checkstyle
* Select the `Local Check Configurations` tab, and click on New.
* Select `External Configuration File` from the drop down menu.
* Enter a name for the configuration such as "Simbrain Checkstyle"
* Click on Browse and locate the  Simbrain\_Root/etc/checkstyle.xml file and click OK.
* Select Main and select the configuration file that was just imported (e.g. "Simbrain Checkstyle - (Local)") 
* Click the check box labeled Checkstyle active for this project to activate checkstyle and click OK to accept the settings. Eclipse will now ask to rebuild the project, click OK and any outstanding checkstyle errors will now be displayed.

### Other Checkstyle in Eclipse Notes ###

One quick way to fix checkstyle formatting  errors is to invoke the format command.

This still does not solve trailing whitespace problems, and in fact adds some trailing whitespace that checkstyle will complain about.  A quick way to fix this is by adding a key binding so that control-R calls the eclipse command "Remove Trailing Whitespace".  Here are the steps:

  1. Eclipse (Or Window) > Preferences > General > Keys > "Remove Trailing WhiteSpace"
  1. In binding click "control R".
  1. Click OK

With these two steps you can easily clear up a lot of checkstyle errors quickly, by doing invoking the format command (control-shift-F) then remove trailing white space (control-R).

Note that since our checkstyle requires spaces, this may have to be changed in older versions of  Eclipse.  Here's an entry on how to do it:

http://blog.dotkam.com/2007/03/21/changing-tabs-to-spaces-in-eclipse/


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