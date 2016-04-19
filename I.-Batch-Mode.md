The Batch Mode and the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface) are useful to run repetitions of interesting observations of particular simulation configurations that need to be further explore. The [output files](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files) of the repetitions run by these methods can be analized with any statistical tool that allows the reading of csv.

As opposed to the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface), the Batch Mode offers a graphical user interface to easy run the experiments. In order to access the Batch Mode, you click on `Simulation -> Batch Mode`. There is two general tests that can be performed with the batch mode

##### 1. Testing convergence states of simulations (from configuration files):

Which is the ("average") final state (meassured in any [response variable](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) , e.g. **cultures**, i.e. cultural diversity) that is produced given one or several [initial configurations of the simulation](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)? 

![Configuration Files (Batch Mode)]()

All we need to do is add the configuration files that we want to test with the Add File button ![Add File](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/document-open.png). In order to generate configuration files, please check [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters). Apart from configuration files you can also providad [saved simulation states files](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation), but the simulation would not resume from the saved state; the file will only be used to read the parameters from it. You can also add an entire folder that contains configuration files with the Add Folder button ![Add Folder](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/document-open-folder.png), or restart the configuration file list with the Clear Button ![Clear Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/edit-clear-list.png).

Then, you should decide on the amount of times you want to repeat the simulation with the Repetions selector. To be sure, each repetition will initialize the simulation with completely from scratch (e.g. it will randomly choose completely initial cultural traits). Once this is ready, you can start the simulation ![Play Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/media-playback-start.png), and then pause it ![Pause Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/media-playback-pause.png) or stop it ![Stop Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/media-playback-stop.png). As opposed to the main controls, when you stop the simulation ![Stop Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/media-playback-stop.png) and start it again ![Play Button](https://raw.githubusercontent.com/robertour/cultural-simulations/master/src/simulator/img/media-playback-start.png) you don't resume from the stored state but start a complete new set of simulations from scratch. Nonetheless the states of the simulations are stored in the [simulations folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files). If you wish, you could resume this states 

##### 2. Testing the effect of an event in simulation sets (from [results folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files)): 

Given a particular set of simulation states (produced by a particular configuration), what is the effect (meassured in any [response variable](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) but usually **traits similarity** is a good starting point) of an (event)[https://github.com/robertour/cultural-simulations/wiki/D.-Events]? And from here, it is easy to jump to compare the effects of the event in two simulation configurations if the simulation set was produced by two particular configurations. In case you need to test two events, you will have to run two experiments, on per tested event.

##### A. Testing convergence states of simulations



##### B. Testing the effect of events in simulation sets

