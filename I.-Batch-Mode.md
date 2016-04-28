The Batch Mode and the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface) are useful to run repetitions of interesting observations of particular simulation configurations that need to be further explore. The [output files](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files) of the repetitions run by these methods can be analized with any statistical tool that allows the reading of csv.

As opposed to the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface), the Batch Mode offers a graphical user interface to easy run the experiments. In order to access the Batch Mode, you click on `Simulation -> Batch Mode`. There is two general tests that can be performed with the batch mode

##### 1. Testing convergence states of simulations (From [Configuration Files](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)):

Which is the ("average") final state (meassured in any [response variable](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) , e.g. **cultures**, i.e. cultural diversity) that is produced given one or several [initial configurations of the simulation](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)? The first tab (From Configuration Files) of the Batch Mode provides this functionality.

![From Configuration Files (Batch Mode)](./img/BatchMode-ConfFiles.png)

All we need to do is add the configuration files that we want to test with the Add Files button ![Add File](./icons/edit-clear-list.png).

Then, you should decide on the amount of times you want to repeat the simulation with the Repetions selector. To be sure, each repetition will initialize the simulation with completely from scratch (e.g. it will randomly choose completely initial cultural traits). Once this is ready, you can start the simulation ![Play Button](./icons/media-playback-start.png) you don't resume from the stored state but start a complete new set of simulations from scratch. Nonetheless the states of the simulations are stored in the [simulations folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files). If you wish, you could resume these states by indicating the corresponding Results Folder in the From Results Folder tab.

##### 2. Testing the effect of an event in simulation sets (From [Results Folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files)): 

Let's assume that you would like to test the effect (meassured in any [response variable](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables), e.g. **traits similarity**) of a [simple or composed event](https://github.com/robertour/cultural-simulations/wiki/D.-Events) in the set of simulation states generated in the previous state. The second tab (From Results Folder) of the Batch Mode provides this functionality.

![From Results Folder (Batch Mode)](./img/BatchMode-ResultFolder.png)

The input will be a [result folder](./icons/document-open-folder.png). Usually the selected folder will be one generated with the first tab (From Configuration Files). This result folder contains the final states of the simulations that will be tested against a particular singular or composed [event] that was previously store in the main interface (See [4. Events](https://github.com/robertour/cultural-simulations/wiki/D.-Events)). 

In order to select the events, you just have to load the saved file with the Load Button ![Load Button](./icons/edit-clear-list.png).

Then, you decide on the amount of times you want to **repeat the event** in each simulation state with the Event Repetions selector. *Notice that the event will be executed in each simulation state, so if you previously run 10 repetitions in From Configuration Files tab and now you are repeating the event 10 times, you will be executing 100 simulations!!!.* Repeating events are usefull when the event is not deterministic, for example for the [Uniform and Normal Distribution](https://github.com/robertour/cultural-simulations/wiki/D.-Events). In the case of a Normal or Neuman distributions, it makes more sense when the center of the event is selected randomly (i.e. when the row an col parameters are -1). If you don't select any event, you will be basically resuming the simulation set from the saved simulation states. 

Once this is ready, you can start the simulation ![Play Button](./icons/media-playback-start.png) you don't resume from the stored state but start a complete new set of simulations from scratch. Nonetheless the states of the simulations are stored in the [simulations folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files). If you wish, you could resume these states by indicating the corresponding Results Folder.
