# Adding a new network type

Here is an example of adding a new network type to Simbrain.

1. Create the network class in the [network.subnetworks](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/subnetworks) package.  You can copy and paste an existing class that is similar to the one you want to create.

2. Make a creation dialog class in the [gui.dialogs.network](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/network) package.   You may later also add an edit dialog here.

3. Add appropriate code to [NetworkActionManager.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/NetworkActionManager.java), in particular the method `getNewNetworkActions()`.   This will make the network type actually show up in the Simbrain GUI.  

4. Add a documentation page and links to it in [docs.Pages.Network] (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network).


# Adding a new neuron type

1. Create the neuron rule class in the [network.neuron_update_rules](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/neuron_update_rules) package.  You can copy and paste an existing class (e.g. `LinearRule.java`) that is similar to the one you want to create.

2. Make a rule panel in the [network.gui.dialogs.neuron.rules_panels](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels) package.  This is used in the neuron creation and edit dialogs.

3. Update the list of neuron types and their associations with rule panels in [AbstractNeuronRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/AbstractNeuronRulePanel.java).

4. Add a documentation page and links to it in [docs.Pages.Network]  (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network) and the `neuron` subdirectory.  The name of the html document must match the name of the neuron rule in order for the "doc" button to work in the neuron dialog.  The pattern is easy to explain by example: linearRule.java maps to Linear.html.


The process is similar for adding new synapse types.