
### Execute a simulation and save its state:

 1. Start the Cultural Simulator:

 ![Main Interface](https://github.com/robertour/cultural-simulations/blob/master/wiki/Quick-Starter-Initial.png)

 2. Click the Play Button ![Play Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-start.png) and let it run until the simulation stops (or press the Stop Button ![Stop Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-stop.png) to stop it if it is taking to long). The resulting cultures are displayed in the top-left colorful panel (Belief Spaces Panel) of the interface (for other panels and more details, please see Informational Space Panels). The response variables are displayed on the right Graph Panels (see Graph Panels for more information):

 ![Main](https://github.com/robertour/cultural-simulations/blob/master/wiki/Quick-Starter-Stop.png)

 3. Save the current state of the simulation by clicking on the Save State Button ![Save State](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png). From now on, you can resume the simulation from this state. You can also save this state as a file by clicking on `File -> Save Simulation State` and, of course, recover it (`File -> Load Simulation State`).

 4. The initial configuration of the simulation can be modified in `Simulation -> Parameters` (See [Setting Up Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Setting-Up-Initial-Parameters) for more details)

### Execute events in the simulation:

 1. Let's continue the simulation by clicking on the Play Button ![Play Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-start.png) again.

 2. While running, introduce any of the Single Event Panels (see below) by clicking in the Execute Event Buttons ![Execute Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/arrow-right.png)

 ![Event Panel](https://github.com/robertour/cultural-simulations/blob/master/wiki/Quick-Starter-EventPanel.png)

 3. You can also execute Composed Events by using the Add Event Button ![Add Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/arrow-right.png). The events will be added to the Event Set panel, and execute them alltogether with the respective Execute Composed Event Button ![Execute Composed Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/go-jump-locationbar.png) in the Event Set Panel. 

 ![Event Set](https://github.com/robertour/cultural-simulations/blob/master/wiki/Quick-Starter-EventSet.png)

 4. The Event Set Panel also allow you to Save Composed Events ![Save Composed Events](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/document-save.png) and Load Composed Events ![Load Composed Events](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/document-open.png), an important feature when it comes to run big experiments in Batch Mode (See Batch Mode). 

 5. The Single Events can be configured by clicking in the Configure Event Button ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png). For more details, go to Configuring Events.

### Restore the simulation state, and compare two events:

 1. To go back to the state saved previously, then just Stop the simulation ![Stop Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-stop.png) and click in the Reload State Button ![Reload State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-undo.png) (or loading a previously saved file with `File -> Load Simulation State`).

 2. Click on the Execute Event Button ![Execute Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/arrow-right.png) of **Genocide**

 3. Now click the Play Button ![Play Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-start.png), and wait some iterations; the iterations can be found in the progression bar, after the `@` you will find two numbers separated by a bar `|` (`@ E|I`): `E` refers to the Epoch (how many times the simulation state has been saved until this point of time) and `I` refers to the number of iterations. The response variables for the saved and current state are also displayed in this Status Bar, so you can compare values with the past. (See Graph Panels for more details). As an illustration, you can check the green line in the bottom-right graph that shows the similarity with the saved state. You can execute more events to see the effects on the similarity with the initial cultural state.

 ![Graph Panel](https://github.com/robertour/cultural-simulations/blob/master/wiki/Quick-Starter-Similarity.png)

 4. Now, Stop the simulation ![Stop Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-stop.png), and click again in the Reload State Button ![Reload State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-undo.png)

 5.  Click on the Execute Event Buttons ![Execute Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/arrow-right.png) of **Invasion**

 6. Repeat Step 3 trying to compare between the effects of **Genocide** and **Invasion** effects. If you notice any difference (or want to make sure a statistical difference would be small), you can use the Batch Mode (see Batch Mode) or run big experiments in remote machines  (See Text-line interface)


