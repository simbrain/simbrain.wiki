## Summary ## 

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK", (2) git and related tools, (3) a build tool, and (4) an IDE like Intellij.  Once you have these programs installed, you must download the source, compile it, and run it.  These steps are all described below.

## JDK ##

Download and install the latest JDK for your computer following instructions [here](http://java.sun.com/javase/downloads/index.jsp)

## Git and Github ##

For most simple tasks you just use github desktop: https://desktop.github.com/

You can also use git (the tool github is based on) directly from the command line. Information on installing git is here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## IDE ##

See [[setting up your IDE |Configuring-Your-Development-Environment]].

## Build Tool ## 

Build tools are used to run Simbrain from source, and are also used by the IDE. For Simbrain 3.x the build tool we use is ant. For Simbrain 4.x it is gradle.  

Information on installing ant is [here](https://ant.apache.org/)

Information on installing gradle is [here](https://gradle.org/)

You can run Simbrain directly using these tools. To do so, go to the directory where you installed it, and enter

```
ant run
```
or
```
gradle run
```


## Getting the Code ##

Create a directory for Simbrain, open up a terminal or command window, go to that directory, and run:

```
git clone https://github.com/simbrain/simbrain.git
```
(We may move towards a fork / pull request model, which will lead to slight changes in these instructions)

