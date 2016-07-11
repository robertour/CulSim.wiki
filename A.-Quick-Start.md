
### Execute a simulation and save its state:

 1. Start the Cultural Simulator.

 2. Click the **Play Button** ![Play Button](./icons/media-playback-start.png) and let it run until the simulation stops (or press the **Stop Button** ![Stop Button](./icons/media-playback-stop.png) to stop it manually if it is taking to long). The resulting cultures are displayed in one of the four center square **Panels** of the interface, specifically in the top-left colorful panel (titled **Cultural Space**). For other panels and more details on the panels, please see the chapter on [Cultural Panels](./E.-Cultural-Panels). The response variables are displayed on the right hand side of the screen in the way of **Graphs** (titled Energy, Cultures etc) and the and **Status Bar** at the bottom of the interface. For information on this section of the interface, see the chapter on [Graphs and Status Bar](./G.-Graphs-and-Status-Bar):

 ![Main](./img/Quick-Starter-Stop.png)

 3. Save the current state of the simulation by clicking on the **Save State Button** ![Save State](./icons/flag-yellow.png). From now on, you can resume the simulation from this state. You can also **save this state as a file** by clicking on `File -> Save Simulation State` and, of course, recover it (`File -> Load Simulation State`).

 4. The **initial configuration** of the simulation can be modified in `Simulation -> Parameters` (See [Initial Parameters](./B.-Initial-Parameters) for more details).

### Execute Events in the simulation:

 1. Let's continue the simulation by clicking on the **Play Button** ![Play Button](./icons/media-playback-start.png) again.

 2. **Events** can be chosen and set on the left hand side of the interface. You can introduce any of the events by itself as a **Single Event** (see the list below) by clicking on the **Execute Event Button** ![Execute Event Button](./icons/arrow-right.png).

 3. **Single Events** can be configured by clicking the **Configure Event Button** ![Configure Event Button](./icons/configure.png). For more details, see the chapter on [Events](./D.-Events).

 ![Event Panel](./img/Quick-Starter-EventPanel.png)

 4. You can also execute multiple events at the same time by using the **Add Event Button** ![Add Event Button](./icons/go-jump-locationbar.png) to add the selected events to the **Event Set Panel** in the bottom left corner of the interface. 

 ![Event Set](./img/Quick-Starter-EventSet.png)

 5. The **Event Set Panel** also allows you to **Save Composed Events** ![Save Composed Events](./icons/document-open.png), an important feature if you are running big experiments in Batch Mode (See [Batch Mode](./I.-Batch-Mode)). 


### Restore the simulation state, compare single event with initial saved state and compare two events:

 **Restore simulation state:**

 1. Play the simulation by clicking on the **Play Button** ![Play Button](./icons/media-playback-start.png). 

 2. Save the current state of the simulation by clicking on the **Save State Button** ![Save State](./icons/flag-yellow.png). You can also **save this state as a file** by clicking on `File -> Save Simulation State`.

 3. After the simulation runs for some iterations, you can go back to a previously saved state, by pressing the **Reload Simulation Button** ![Reload Simulation Button](./icons/edit-undo.png) (or reload a previously saved file with `File -> Load Simulation State`).

 **Compare Single Event with Initial Saved State:**

 4. Execute the Single Event called **Decimation** by clicking on the **Execute Event Button** ![Execute Event Button](./icons/arrow-right.png) of the Decimation panel (second-last panel on the left hand side of the interface).

 5. Click the **Play Button** ![Play Button](./icons/media-playback-start.png), and wait some iterations. You can now visually see the difference between the **Original Run** (started from the Saved State, without Event) and the **Decimation Run** (started from the Saved State with Decimation Event) in the center **Panels** and the **Graphs** and the **Status Bar**. 

 6. To compare the difference between the Saved State and the new state at any point following the Event, check the **Status Bar** (the bar at the very bottom of the interface, blue font) for detailed information. You can also for example follow the trend of the green line in the top-right graph titled **Energy** (and the example graphic below). It shows the **Pixel Similarity** of the current to the saved state. For more information on how to read this graph, see [Pixel Similarity](./F.-Response-variables#simulation-measurements). 

 7. You can execute more events to see the effects of those particular events on the similarity between initial state and new state.

 ![Graph Panel](./img/Quick-Starter-Similarity.png)

 **Compare two events:**

 8. Go back to your previously saved state, by pressing the **Reload Simulation Button** ![Reload Simulation Button](./icons/edit-undo.png) (or reload a previously saved file with `File -> Load Simulation State`).

 9. Click on a different **Execute Event Button** ![Execute Event Button](./icons/arrow-right.png) for example the one called **Foreigners (Settlement)**.

 10. Visually compare the effects that executing **Decimation** and executing **Foreigners (Settlement)** had on the panels and graph outputs. If you notice differences (or want to test statistical differences), you can use the **Batch Mode** (see [Batch Mode](./I.-Batch-Mode).) You can also run bigger experiments in **remote machines** (See **[Command Line Interface](./J.-Command-Line-Interface)**).
