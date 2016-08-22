The Batch Mode and the [Command Line Interface](./J.-Command-Line-Interface) are useful to run repetitions of interesting observations of particular simulation configurations that need to be further explored. The [output files](https://github.com/robertour/CulSim/wiki/H.-Output-Files) of the repetitions from this method can be analyzed with any statistical tool that reads csv.

As opposed to the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface), the Batch Mode offers a graphical user interface to easily run the experiments. In order to access the Batch Mode, you click on `Simulation -> Batch Mode`. There are two general tests that can be performed in Batch Mode:

##### 1. Testing convergence states of simulations (From [Configuration Files](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)):

Which is the ("average") final state (measured in any [response variable](https://github.com/robertour/CulSim/wiki/F.-Response-variables) , e.g. **cultures**, i.e. cultural diversity) that is produced given one or several [initial configurations of the simulation](https://github.com/robertour/CulSim/wiki/B.-Initial-Parameters)? The first tab (From Configuration Files) of the Batch Mode provides this functionality.

![From Configuration Files (Batch Mode)](./img/BatchMode-ConfFiles.png)

All you need to do is add the configuration files that you want to test with the Add Files button ![Add File](./icons/document-open-data.png).

You should then decide on the number of times you want to repeat the simulation with the Repetitions selector. To be sure, each repetition will initialize the simulation from scratch (e.g. it will randomly choose new initial cultural traits). Once this is ready, you can start the simulation ![Play Button](./icons/media-playback-start.png). This does not resume from the stored state, however, the states of the simulations are stored in the [simulations folder](https://github.com/robertour/CulSim/wiki/H.-Output-Files). If you wish, you can resume these states by indicating the corresponding Results Folder in the From Results Folder tab.

##### 2. Testing the effect of an event in simulation sets (From [Results Folder](https://github.com/robertour/CulSim/wiki/H.-Output-Files)): 

Let's assume that you would like to test the effect (measured in any [response variable](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables), e.g. **traits similarity**) of a [simple or composed event](https://github.com/robertour/cultural-simulations/wiki/D.-Events) in the set of simulation states generated in the previous state. The second tab (From Results Folder) of the Batch Mode provides this functionality.

![From Results Folder (Batch Mode)](./img/BatchMode-ResultFolder.png)

The input will be a [result folder](./icons/document-open-folder.png). Usually the selected folder will be the one generated with the first tab (From Configuration Files). This results folder contains the final states of the simulations that will be tested against a particular singular or composed [event] that was previously stored in the main interface (See [4. Events](https://github.com/robertour/cultural-simulations/wiki/D.-Events)). 

In order to select the events, you load the saved file with the Load Button ![Load Button](./icons/document-open-data.png).

You then decide on the number of times you want to **repeat the event** in each simulation state. You do this with the Event Repetitions selector. 
*Note that the event will be executed in each simulation state, so if you previously ran 10 repetitions from the Configuration Files tab, and now you are repeating an event 10 times, you will be executing 100 simulations.* 

Repeating events is useful when the event is not deterministic, for example for [Uniform and Normal Distributions](https://github.com/robertour/cultural-simulations/wiki/D.-Events). In the case of Normal or Neumann distributions, it makes more sense to select the center of the event randomly (i.e. set the row and col parameters at -1). If you don't select an event, you are basically resuming the simulation set from the saved simulation state.
