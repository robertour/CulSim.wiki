The simulation advances in **iterations**. An iteration has passed when all agents have had on average one opportunity of interaction (i.e. an agent transmitting a trait to another agent). The number of opportunities to interact is the same as the number of agents in the system, however, not necessarily all agents receive an opportunity in each iteration, because agents are selected randomly for interaction. Additionally, agents might reject the interaction for several possible reasons outlined in the rules of each model (See [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)), which is why we call it a number of opportunities, and not a number of interactions, per iteration.

Progress of the simulation is not registered by iteration, instead, there are **checkpoints**. A checkpoint occurs per every `s` iterations. The parameter for `s` is [Speed](https://github.com/robertour/CulSim/wiki/C.-Control-the-simulation#controlling-the-speed). We have also covered how to set the value for Speed in the chapter on [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)). 

### Checkpoints

During a **Checkpoint**, all the following steps occur:

 1. **[Response Variables](./F.-Response-variables)** are calculated according to the current state of the simulation.
 2. Response variables are sent to the **[progression output file(s)](./H.-Output-Files)**.
 3. **[Cultural Panels](./E.-Cultural-Panels)**, **[Graphs and Status Bar](./G.-Graphs-and-Status-Bar)** are updated with the current results.
 4. The simulation checks for **current queued [Events](./D.-Events)** and executes them, if any.
 5. The simulation checks if the simulation has been paused via the **Pause Button ![Pause Button](./icons/media-playback-pause.png)**

### Main Controls

The **Main Controls** of the simulation are in the top-left corner of the interface.  Controls can also be found in the in the `Controls` menu.

![Main Controls](./img/Control-Controls.png)

From this bar, you can start the simulation via the **Play Button** ![Play Button](./icons/media-playback-start.png) and stop it via the **Stop Button** ![Stop Button](./icons/media-playback-stop.png) or the **Pause Button** ![Pause Button](./icons/media-playback-pause.png). However, there are a few important things to consider when using the latter two:

* Their actions will take effect only at a checkpoint. Depending on the speed parameter, you might have to wait until their effects are processed.

* The main difference between pausing and stopping the simulation is that stop will store final file results. When the Play Button ![Play Button](./icons/media-playback-start.png) is pressed after you have stopped the simulation, a new result folder will be generated in the workspace (see [Output Files](https://github.com/robertour/CulSim/wiki/H.-Output-Files) for details). Pause is non-intrusive. It freezes the simulation without further implications. Pausing also does not allow for saving or reloading simulation states. Visually, there is no difference between Pause and Stop.

The two last buttons (both yellow) in the main control area are straightforward. You can save the current state of the simulation by clicking on the **Save State Button** ![Save State](./icons/flag-yellow.png). You can also save this state as a file by clicking on `File -> Save Simulation State`. After the simulation runs for some iterations, you can go back to a previously saved state, by pressing the **Reload Simulation Button** ![Reload Simulation Button](./icons/edit-undo.png) (or reload a previously saved file with `File -> Load Simulation State`). 

One use of these two buttons is that the Saved State can become the state against which the progressing state of the simulation is compared, for example to compare how similar the results of Saved State and Current State are at any given moment. You can read further on this topic in the chapter on [Response Variables](https://github.com/robertour/CulSim/wiki/F.-Response-variables). The response variables of both states, saved and current, can also be observed in the [Status Bar](https://github.com/robertour/CulSim/wiki/G.-Graphs-and-Status-Bar#stats-bar) on the bottom of the interface (blue font), while the [Graphs](https://github.com/robertour/CulSim/wiki/G.-Graphs-and-Status-Bar#graph-panels) are useful to note visual changes in the progression. A quick guide for this process is provided at the end of the [Quick Start](https://github.com/robertour/CulSim/wiki/A.-Quick-Start#restore-the-simulation-state-compare-single-event-with-initial-saved-state-and-compare-two-events) chapter.

### Simulation states files

Apart from saving and reloading a state on memory with the **Save State Button** ![Save State](./icons/flag-yellow.png), it is possible to save a state in a file with `File -> Save Simulation State` and then recover it via `File -> Load Simulation State`. This can be useful for several things:

 * Multiple saved files can be stored and accessed successively to compare many different [Events](https://github.com/robertour/CulSim/wiki/D.-Events).

 * It is possible to run multiple instances of the program, loading different files in each one.

 * Saved State files can be opened in the parameters dialog (See [Setting Up Initial Parameters](https://github.com/robertour/CulSim/wiki/B.-Initial-Parameters)).

 * Saved State files can be used to run simulations in [Batch Mode](https://github.com/robertour/CulSim/wiki/I.-Batch-Mode).

### Controlling Speed

Right below the Main Controls, you can find the **Speed Bar**:

![Speed Controller](./img/Control-Speed.png)

The Speed Bar controls the simulation speed via reduction or increase of the frequency of updates on the screen. Lower values cause the simulation to run for a longer time span, as updates are provided more often. The value next to the Speed label (set at 100 in the above figure) shows how many iterations have to pass in order for a checkpoint to occur. Several important things happens during checkpoints: 

* Results are calculated from the current state of the simulation

* The current response variables are sent to the results files (See Output Files)

* The interface is updated with the current results

* The simulation checks for current queued events and execute them, if any. 

It is called speed because it affects how fast the simulation will take since the calculation of the results is costly. The events are calculted always in a checkpoint because, in this way, we can make sure they are visualized in the interface. This also affects the reactions to changes on the speed bar, i.e. when the bar is slided towards a different speed, it could take some time to update because the current checkpoint needs to finish in order to update the variable. The results on the results file for the current simulation (See Output) will also be affected because the current results are sent during checkpoints; basically the results would not be stored in regular intervales (in terms of number of iterations).


