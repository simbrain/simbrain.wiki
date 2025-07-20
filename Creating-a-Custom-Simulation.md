# Creating Custom Simulations in Simbrain

Simbrain provides a powerful environment for creating custom simulations using Kotlin or Java. This allows for a high degree of flexibility and control over your simulations, enabling you to go beyond the built-in GUI tools.

## Getting Started

The best way to start is by exploring the existing simulations. You can find them in the `src/main/kotlin/org/simbrain/custom_sims/simulations` directory. Try running a few to see what's possible, and then try modifying them to get a feel for how they work.

### Setting up a Kotlin Simulation

1.  **Set up your environment:** Follow the instructions [here](https://github.com/simbrain/simbrain/wiki/Running-From-Source) to get the Simbrain source code and set up your development environment. IntelliJ is the recommended IDE.
2.  **Register your simulation:** Open the `RegisteredSimulations.kt` file. You can find this file quickly by using the "Search Everywhere" feature (Shift-Shift) in IntelliJ.
3.  **Add your simulation:** Add a new entry to the `RegisteredSimulations.kt` file, using the existing simulations as a template.
4.  **Create your simulation file:** Copy an existing simulation file from `src/main/kotlin/org/simbrain/custom_sims/simulations` to use as a starting point. The `projectionSim.kt` file is a good one to begin with.

### Setting up a Java Simulation

While Kotlin is the recommended language, you can still use Java to create simulations.

1.  **Find and copy `TestSim.java`:** Locate this file and make a copy of it.
2.  **Register your simulation:** Add your new Java simulation to the `RegisteredSimulations.kt` file. Note that Java simulations are instantiated with `()`.
3.  **Implement your logic:** The main logic for your simulation will go in the `run` function.

## Fine-Tuning Your Simulation

*   **Adjusting boundaries:** To set the boundaries of your components, arrange them as you like in the GUI, then open the Simbrain console (Tools > Console) and use the `componentBounds()` command. You can see a list of other useful commands by typing `tips()`.
*   **Laying out networks:** Hover over the interaction boxes in the network editor to see the coordinates for laying out your neurons.

## Adding Documentation

You can add documentation to your simulation using a `DocViewer` component. This allows you to provide information and instructions directly within your simulation.

```kotlin
val doc = addDocViewer("My Simulation", """
# My Simulation

This is a custom simulation that does...
""")
```

## Custom Update Actions

You can create custom update actions to control the order in which components and couplings are updated. This is useful for situations where the default buffered update is not sufficient.

```kotlin
workspace.addUpdateAction("My Custom Update") {
    // Your custom update logic here
}
```

## Odor World Specifics

When working with `OdorWorld` components, keep the following in mind:		

*   The `place` command sets the window size, not the world size.
*   The world size is determined by the underlying `TileMap`. You can set the world size using `fitWorldToFrameSize()` or `updateMapSize()`.
*   `fitFrameToWorld()` zooms the view to show the entire world.

By following these guidelines, you can create powerful and customized simulations to explore a wide range of neural network concepts.
