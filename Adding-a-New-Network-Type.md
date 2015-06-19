# Adding a new network type

Here is an example of adding a new network type to Simbrain.

1. Create the class for this network type in src.org.network.subnetworks.  You can copy and paste an existing class that is similar to the one you want to create.

2. Make a creation dialog class in src.org.network.gui.dialogs.network.   You may later also add an edit dialog here.

3. Add appropriate code to org.network.gui.NetworkActionManager.getNewNetworkActions().   This will make the network type actually show up in the Simbrain GUI.  

The process is similar for adding new neuron and synapse types.