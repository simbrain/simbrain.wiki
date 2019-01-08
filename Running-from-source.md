## Summary ## 

To run Simbrain from source code, you will need to install (1) the java development kit or "JDK", (2) git, and (3) ant.  You will probably also want to use some kind of IDE like Eclipse or Intellij.  Once you have these programs installed, you must download the source, compile it, and run it.  These steps are all described below.

## JDK ##

Download and install the latest JDK for your computer following instructions [here](http://java.sun.com/javase/downloads/index.jsp)

## Git ##

Information on installing git is here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

## Ant ##

[Ant](https://ant.apache.org/) is a tool for building java programs.  It is being phased out and replaced by [gradle](https://gradle.org/) for Simbrain 3.1 and later, but remains in use for 3.0X releases. Note that if you install an IDE you might not need to use Ant at all.

Ant is included by default on some systems. If not, you can download ant [here](http://ant.apache.org/bindownload.cgi) and follow [these directions](http://ant.apache.org/manual/install.html)

On Mac, you can install ant using brew. You can install brew using [these directions](http://brew.sh/) and then at the terminal enter:

```
brew install ant
```

## Verify  ##

You can verify you have these tools at the command line by entering

```
javac
ant
git
```

If something besides an error comes back, you have installed them successfully. 

## Getting the Code ##

Create a directory for Simbrain, open up a terminal or command window, go to that directly, and run:

```
git clone https://github.com/simbrain/simbrain.git
```

## Run From Command Line ## 

To run Simbrain go to the directory where you installed it, and enter

```
ant run
```

## Run From IDE ##

See [[setting up your IDE |Configuring-Development-Environment]].
