### Main Controls

The **Main Controls** of the simulation can be found in the top-left buttons of the interface.

![Main Controls](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Control-Controls.png)

In this bar, you can Start ![Play Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-start.png), Pause ![Pause Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-pause.png), Stop ![Stop Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-stop.png), and Restart ![Restart Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-skip-backward.png) the simulation, save current state of the simulation ![Save State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png), and reload the saved state of the simulation ![Reload Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-undo.png). This controls can also be found in the in the `Controls` menu.

The first four buttons are straight forward in the way they work. However, there are a few important things to consider regarding the Pause ![Pause Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-pause.png) and Stop ![Stop Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-stop.png) buttons:

* Their actions can take a little while to take effect because this actions are checked only on a checkpoint, so depending on the speed parameter (see below regarding the speed bar or [Setting Up Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Setting-Up-Initial-Parameters)) you will have to wait in order to pause or stop the simulation.

* The main difference between pausing and stopping the simulation is that stopping will store the final file results. When the Play Button ![Play Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/media-playback-start.png) is pressed after stopping the simulation a new result folder will be generated in the workspace (See Output Files for details). Pause is non intrusive, it just freezes the simulation and shouldn't have any further implications. Visually, pausing and stopping don't show any difference except that pausing don't allow for saving or reloading simulation states.

The last two buttons are initially straightforward. The save current state button ![Save State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png) will keep a copy of the current simulation state, whereas the reload button ![Reload Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-undo.png) will recover this state after resuming the progression. However, they also provide a subtle feature; the saved state will become the state against which the current state of the simulation is compared, e.g. to check for the similarity (See Response Variables). The response variables of both states, saved and current, are showed in the Status Bar on the bottom, whereas the graphs shows their progression.

### Simulation states files

Apart from saving and reloading a state on memory with the Save State ![Save State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png) and Reload ![Reload Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-undo.png) button, it is possible to save a state in a file with `File -> Save Simulation State` and `File -> Load Simulation State`. This can be useful for several things:

 * It can be used as a more persistent way of saving and loading the simulation to compare different events (See Executing Events)

 * Different final states can be stored and then open on different instances of the program.

 * Any stored state file can be open in the parameters dialog (See [Setting Up Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Setting-Up-Initial-Parameters))

 * Any stored state file can be used to run simulation in the Batch Mode (See [Batch Mode]())

### Controlling the speed

Below the Main Controls (figure above), there is the **Speed Bar**:

![Speed Controller](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Control-Speed.png)

The Speed Bar will control the simulation speed by different mechanisms, the most obvious being the reduction the frequency of updates in the screen: lower values causes the simulation to end later, but (and because) updates the simulation more often. The value next to the Speed label (100 in the above figure) shows how many iterations have to pass in order for a checkpoint to occur. Several important things happens during checkpoints: (1) results are calculated from the current state of the simulation, (2) the current response variables are sent to the results files (See Output Files), (3) the interface is updated with the current results, and (4) the simulation checks for current queued events and execute them, if any. 

It is called speed because it affects how fast the simulation will take since the calculation of the results is costly. The events are calculted always in a checkpoint because, in this way, we can make sure they are visualized in the interface. This also affects the reactions to changes on the speed bar!, i.e. when the bar is slided towards a different speed, it could take some time to update because the current checkpoint needs to finish in order to update the variable. The results on the results file for the current simulation (See Output) will also be affected because the current results are sent during checkpoints; basically the results would not be stored in regular intervales (in terms of number of iterations).


