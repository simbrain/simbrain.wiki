# Adding a new network type

Here is an example of adding a new network type to Simbrain.

1. Create the class for this network type in the [org.network.subnetworks](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/network) package.  You can copy and paste an existing class that is similar to the one you want to create.

2. Make a creation dialog class in the [org.network.gui.dialogs.network](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/network) package.   You may later also add an edit dialog here.

3. Add appropriate code to [NetworkActionManager.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/NetworkActionManager.java), in particular the method `getNewNetworkActions()`.   This will make the network type actually show up in the Simbrain GUI.  

The process is similar for adding new neuron and synapse types.

# Adding a new neuron type

The list of neuron types in [AbstractNeuronRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/AbstractNeuronRulePanel.java) must be maintained