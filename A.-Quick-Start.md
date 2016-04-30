
### Execute a simulation and save its state:

 1. Start the Cultural Simulator.

 2. Click the **Play Button** ![Play Button](./icons/media-playback-start.png) and let it run until the simulation stops (or press the **Stop Button** ![Stop Button](./icons/media-playback-stop.png) to stop it manually if it is taking to long). The resulting cultures are displayed in one of the four center square **Panels** of the interface, specifically in the top-left colorful panel (titled **Cultural Space**). For other panels and more details on the panels, please see the chapter on [Cultural Panels](./E.-Cultural-Panels). The response variables are displayed on the right hand side of the screen in the way of **Graphs** and **Status Bars** (titled Energy, Cultures etc). For information on this section of the interface, see the chapter on [Graphs and Status Bars](./G.-Graphs-and-Status-Bar):

 ![Main](./img/Quick-Starter-Stop.png)

 3. Save the current state of the simulation by clicking on the **Save State Button** ![Save State](./icons/flag-yellow.png). From now on, you can resume the simulation from this state. You can also **save this state as a file** by clicking on `File -> Save Simulation State` and, of course, recover it (`File -> Load Simulation State`).

 4. The **initial configuration** of the simulation can be modified in `Simulation -> Parameters` (See [Initial Parameters](./B.-Initial-Parameters) for more details).

### Execute Events in the simulation:

 1. Let's continue the simulation by clicking on the **Play Button** ![Play Button](./icons/media-playback-start.png) again.

 2. **Events** can be set and chosen on the left hand side of the interface. You can introduce any of the events by itself (as a **Single Event**) from one of the panels (see the list below) by clicking on the **Execute Event Button** ![Execute Event Button](./icons/arrow-right.png).

 3. **Single Events** can be configured by clicking in the **Configure Event Button** ![Configure Event Button](./icons/configure.png). For more details, see the chapter on [Events](./D.-Events).

 ![Event Panel](./img/Quick-Starter-EventPanel.png)

 4. You can also execute multiple events at the same time by using the **Add Event Button** ![Add Event Button](./icons/go-jump-locationbar.png) to add the selected events to the **Event Set Panel** at the bottom left corner of the interface. 

 ![Event Set](./img/Quick-Starter-EventSet.png)

 5. The **Event Set Panel** also allows you to **Save Composed Events** ![Save Composed Events](./icons/document-open.png), an important feature when it comes to run big experiments in Batch Mode (See [Batch Mode](./I.-Batch-Mode)). 


### Restore the simulation state, and compare two events:

 1. To go back to the state saved previously, then just Stop the simulation ![Stop Button](./icons/edit-undo.png) (or loading a previously saved file with `File -> Load Simulation State`).

 2. Click on the Execute Event Button ![Execute Event Button](./icons/arrow-right.png) of **Genocide**.

 3. Now click the Play Button ![Play Button](./icons/media-playback-start.png), and wait some iterations; the iterations can be found in the progression bar, after the `@` you will find two numbers separated by a bar `|` (`@ E|I`): `E` refers to the Epoch (how many times the simulation state has been saved until this point of time) and `I` refers to the number of iterations. The response variables for the saved and current state are also displayed in this Status Bar, so you can compare values with the past. (See Graph Panels for more details). As an illustration, you can check the green line in the bottom-right graph that shows the similarity with the saved state. You can execute more events to see the effects on the similarity with the initial cultural state.

 ![Graph Panel](./img/Quick-Starter-Similarity.png)

 4. Now, Stop the simulation ![Stop Button](./icons/edit-undo.png).

 5.  Click on the Execute Event Buttons ![Execute Event Button](./icons/arrow-right.png) of **Invasion**.

 6. Repeat Step 3 trying to compare between the effects of **Genocide** and **Invasion** effects. If you notice any difference (or want to make sure a statistical difference would be small), you can use the Batch Mode (see Batch Mode) or run big experiments in remote machines  (See Text-line interface).


