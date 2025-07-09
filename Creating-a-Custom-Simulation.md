## Introduction

Custom simulations appear in Simbrain at the top of the Simulation menu.  To create your own custom simulation, follow these directions.  

Note you will have to have java, git, and an IDE installed.  For more on this follow the directions [[here |Configuring-Development-Environment]].

## Setting up your custom simulation

To set up your custom simulation you will go to the simulation package (see below), which contains a set of simulations, each in its own directory.  These directories contain various files,  one of which is a main simulation file that extends and "registered" by [RegisteredSimulations](https://github.com/simbrain/simbrain/blob/Simbrain4/src/main/kotlin/org/simbrain/custom_sims/RegisteredSimulations.kt).  To create your own simulation you can just copy and paste an existing one, and modify it.  The code in these packages is fairly self-explanatory and should be enough to get you started.  But feel free to post to the [forum](http://simbrain.963258.n4.nabble.com/)!

In steps:

* Go to [src/org/simbrain/custom_sims](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/custom_sims)
* Open up the simulations folder
* Create a new folder in this package to house your simulation. Name it appropriately (e.g. RetinaSim).
* Copy and paste another simulation file (e.g. `TestSim/TestSim.java`) and place it in your folder
* In the `getName()` function have it return whatever name you want to appear in the Simbrain menu
* Put your main code to execute the simulation in the run function.  Put in a `System.out.println("Hello world")` so you can later test that your code is executing.
* In  [RegisteredSimulation](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/custom_sims/RegisteredSimulation.java) insert a line that adds your simulation.  Just follow the structure of other simulations listed there.
* Run Simbrain and confirm that your simulation appears under the simulation menu.  Run it, and confirm that "Hello world" is printed to the console.

Now you are ready to start building your custom simulation!