## Summary ## 

This page is for those who want to contribute to Simbrain development or build custom Simbrain scripts or in general modify or add Simbrain code.  We have moved mostly towards IntelliJ and thus we have no up-to-date information on using Eclipse, Netbeans, or other IDEs, though in each case the process will be similar.  

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK", (2) git and related tools, and (3) an IDE, preferably IntelliJ. Once you have these programs installed, you can create a new project in IntelliJ.

## JDK ##

Download and install the JDK for your computer [here](https://aws.amazon.com/corretto/). We currently recommend using java 11, and not java 16.

## Fast Process for Simbrain 4 and IntelliJ ##

1. Run IntelliJ and from the welcome screen, click `Get from VCS`

2. Click GitHub on the left panel, and then search for `simbrain/simbrain` and click `clone`

3. A project will be created. It will take some time to download a bunch of things. 

4. Eventually you will see a gradle window on the right that with a `run` task in it (see below). If Simbrain then runs, you are good to go!

![run task in intellij](https://simbrain.net/images/run_task.png)


## Getting the Code ##

The simbrain code is hosted at github. To get the code:

* First, make this make sure you have an account on http://github.com
* Go to the main Simbrain page. https://github.com/simbrain/simbrain. 

From here there are two choices.

(1) If you just want to play with the code and don't plan on submitting pull requests, simply clone the main repository. To do this, you can use GithubDesktop, or open your command line terminal and enter
```
git clone https://github.com/simbrain/simbrain.git
```
(2) If you plan to make changes and submit [pull requests](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-pull-requests), you must fork the repository and then clone that fork. 
-  Click the `fork` button on the top right of this page. This creates a copy of the Simbrain repository in your personal account
-  Go to your newly forked personal copy of Simbrain at `https://github.com/YOUR_ACCOUNT/simbrain`
-  [Clone](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the repository using GithubDesktop, the command line, or the "fast process" described above.

## IntelliJ Configuration ##

(Note that configuration details for IDE's change frequently. This may already be outdated but it gives a sense of the steps that must be completed.)

First, install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The community edition is free.

Configuration is slightly different for Simbrain 3.x and 4.x. Also note: you should not switch between the Simbrain 3 and 4 branches in one project. If you plan to use both, make a separate Intellij project for each.  

Before you start, be aware of where you cloned your Simbrain repository.  

### Configuration for Simbrain 3

* Select `Import Project`
* Select the Simbrain directory on your machine.
* Select `Create project from existing sources` 
* Click through the defaults.  For SDK choose 1.8 or higher
* To run for the first time go to `Run > Run... > Edit Configurations, + button, select Application`, and enter `Splasher` as the main class and it should find org.simbrain.workspace.gui.Splasher.  Select that.  

### Configuration for Simbrain 4

* Before you start, _be sure_ you have selected the `Simbrain4` branch 
* In Intellij, select `Open or Import Project`  or just `Import Project`
* Select the Simbrain directory
* It should take a few minutes for the project to import
* To run Simbrain, there are two options
1. Click on the `gradle` (elephant) icon on the right, and select `simbrain > tasks > application > run`
1. Create an Intellij run task.  To do this 
    - Go to the `Run` menu and select `Edit Configurations...`
    - Click `+` and select `Application` 
    - In `Use classpath of module` select `simbrain.main`
    - In `Main class` start to type `Splasher` and it should find org.simbrain.workspace.gui.Splasher.  Select that.  

## Running from command line ## 

For Simbrain 3.x the build tool we use is ant. For Simbrain 4.x it is gradle.  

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


