## Summary ## 

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK", (2) git and related tools, and (3) an IDE like Eclipse or Intellij, or a command line tool like ant or gradle.  Once you have these programs installed, you must download the source, compile it, and run it.  These steps are all described below.

## JDK ##

Download and install the latest JDK for your computer following instructions [here](http://java.sun.com/javase/downloads/index.jsp)

## Git and Github ##

For most simple tasks you just use github desktop: https://desktop.github.com/

You can also use git (the tool github is based on) directly from the command line. Information on installing git is here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## IDE ##

See [[setting up your IDE |Configuring-Your-Development-Environment]].

## Getting the Code ##

Create a directory for Simbrain, open up a terminal or command window, go to that directory, and run:

```
git clone https://github.com/simbrain/simbrain.git
```
(We may move towards a fork / pull request model, which will lead to slight changes in these instructions)

## Run From Command Line  ## 

To run Simbrain go to the directory where you installed it, and enter

```
ant run
```
or if you are using gradle

```
gradle run
```

Of course you can also just run using your IDE.

## Ant ##

[Ant](https://ant.apache.org/) is a tool for building java programs. It is being phased out and replaced by [gradle](https://gradle.org/) for Simbrain 4 and later, but remains in use for 3.X releases as a quick way to run from the command line (see above). If install an IDE you do not need to use Ant.

Ant is included by default on some systems. If not, you can download ant [here](http://ant.apache.org/bindownload.cgi) and follow [these directions](http://ant.apache.org/manual/install.html)
On Mac, you can install ant using brew. You can install brew using [these directions](http://brew.sh/) and then at the terminal enter:

```
brew install ant
```

## Troubleshooting  ##

A first step in troubleshooting is verifying that you have the command-line tools discussed here by entering them at that command line, e.g:

```
javac
```
or

```
git
```

If something besides an error comes back, you have installed them successfully.  
