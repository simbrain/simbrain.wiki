(**Note** that with the next major release this will get even easier, since property editors are now handled using annotations. At that point, step 2 below will essentially be removed.  It seems unlikely that many people will want to add neuron and synapse types to the current Simbrain, so until 3.1 is released this page is in a sense defunct, though it can still serve as a useful reference.)

# Adding a new neuron type

Adding new neuron types is just a matter of creating a neuron rule class, and a panel class to represent that neuron rule.  The overall pattern is pretty easy to pick up by example.  See, e.g,  [LinearRule.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/neuron_update_rules/LinearRule.java) and [LinearRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels/LinearRulePanel.java).

There are four steps to creating a new neuron type:

1. Create the neuron rule class in the [network.neuron_update_rules](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/neuron_update_rules) package.  You can copy and paste an existing class (e.g. `LinearRule.java`) that is similar to the one you want to create.

2. Make a rule panel in the [network.gui.dialogs.neuron.rules_panels](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels) package.  This is used in the neuron creation and edit dialogs.  The basic workflow is that you create special property editor component (text fields and drop down boxes) which automatically handle issues relating to inconsistent sets of neurons.  Once these components are created they can simply be laid out as you wish. The [AbstractNeuronRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/AbstractNeuronRulePanel.java) takes care of the rest.   _Note_: If the neuron is a noisy neuron, you must use the components provided by the AbstractNeuronPanel: a noise generator panel and "addNoise" dropdown.  See [LinearRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/rule_panels/LinearRulePanel.java) 

3. Update the list of neuron-rule / neuron-panel associations in [UpdateRulePanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/dialogs/neuron/UpdateRulePanel.java).  It's easy to find the relevant code and follow the pattern. Be sure to put your code in the right place alphabetically so it shows up in the proper place on the dropdown!

4. Add a documentation page for the new neuron type in `{Simbrain_home}/docs/Pages/Network/neuron`, and add a link to that page in [docs.Pages.Network]  (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network).  The name of the html document must match the name of the neuron rule in order for the `help` button to work in the neuron dialog.  For example `LinearRule.java` maps to a doc page called `Linear.html`.

The process is the same for activity generators. 

# Adding a new synapse type

Adding new synapse types is a bit more involved since the  refactor that made adding new neuron types easy has not yet been carried over to synapses; see issue https://github.com/simbrain/simbrain/issues/30.  If you are anxious for this, add a comment there.

# Adding a new subnetwork type

Here is an example of adding a new network type to Simbrain.

1. Create the network class in the [network.subnetworks](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/subnetworks) package.  You can copy and paste an existing class that is similar to the one you want to create.

2. Make a creation dialog class in the [gui.dialogs.network](https://github.com/simbrain/simbrain/tree/master/src/org/simbrain/network/gui/dialogs/network) package.   You may later also add an edit dialog here.

3. Add appropriate code to [NetworkActionManager.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/NetworkActionManager.java), in particular the method `getNewNetworkActions()`.   This will make the network type actually show up in the Simbrain GUI.  

4. If custom menu items or interaction box display are needed add a class to package [subnetworkNodes](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/nodes/subnetworkNodes). Then update the `createSubnetworkNode` method in [NetworkPanel.java](https://github.com/simbrain/simbrain/blob/master/src/org/simbrain/network/gui/NetworkPanel.java)

5. Add a documentation page and links to it in [docs.Pages.Network] (https://github.com/simbrain/simbrain/tree/master/docs/Pages/Network).