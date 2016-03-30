# Adding a new neuron type
(This is based on the current code repository, which includes changes that have not made it in to the new release).  

Adding new neuron types to Simbrain is now quite easy.   Simply create an appropriate neuron rule class, and a panel class to represent it (and add one more line of code, and documentation).   The rule and panel classes follow a fairly straightforward pattern that is easy to learn by example.  See, for example [LinearRule.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/neuron_update_rules/LinearRule.java) and [LinearRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels/LinearRulePanel.java).

There are four steps to creating a new neuron type:

1. Create the neuron rule class in the [network.neuron_update_rules](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/neuron_update_rules) package.  You can copy and paste an existing class (e.g. `LinearRule.java`) that is similar to the one you want to create.

2. Make a rule panel in the [network.gui.dialogs.neuron.rules_panels](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels) package.  This is used in the neuron creation and edit dialogs.  The panel is handled by creating special property editor text fields and drop down boxes which automatically take care of editing potentially inconsistent sets of neurons.  Once these components are created they can simply be laid out as you wish and the [AbstractNeuronRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/AbstractNeuronRulePanel.java) takes care of the rest.   If the neuron is a noisy neuron the AbstractNeuronPanel also provides a panel and choicebox by default.  See [LinearRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels/LinearRulePanel.java) 

3. Update the list of neuron types and their associations with rule panels in [UpdateRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/UpdateRulePanel.java).

4. Add a documentation page and links to it in [docs.Pages.Network]  (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network) and the `neuron` subdirectory.  The name of the html document must match the name of the neuron rule in order for the "doc" button to work in the neuron dialog.  The pattern is easy to explain by example: linearRule.java maps to Linear.html.

The process is the same for activity generators.  It is not yet similar for adding new synapse types (the refactor that produced these has not yet been carried over to synapses; see issue https://github.com/simbrain/simbrain/issues/30).

# Adding a new network type

Here is an example of adding a new network type to Simbrain.

1. Create the network class in the [network.subnetworks](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/subnetworks) package.  You can copy and paste an existing class that is similar to the one you want to create.

2. Make a creation dialog class in the [gui.dialogs.network](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/network) package.   You may later also add an edit dialog here.

3. Add appropriate code to [NetworkActionManager.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/NetworkActionManager.java), in particular the method `getNewNetworkActions()`.   This will make the network type actually show up in the Simbrain GUI.  

4. Add a documentation page and links to it in [docs.Pages.Network] (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network).