The Cultural Simulator uses a workspace directory, which is the directory that contains the results folder, another directory where the results are stored. An execution could be composed by one simulation which is the case when the main controls of the simulation are used (See [C. Control the simulation](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation)), or by several simulations (either repetitions of the same or different configurations) which is the common case when the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface) are used. In either case, the output structure inside a result folder is the same.

When using the [main interface](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation), the results folder name is **`results`**, however if there is already a folder with that name then a number is added after the name, e.g. **`results0`**. This happens quite often, so you will always find the results of your last execution in the folder with the highest number after the results. When using the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode), the results folder name is **`batchmode`**, and the same ennumeration rules apply.

The following is the structure inside a result folder regardless if it was generated with the [main interface](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation), the [batch mode interface](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [command line interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface):

* **`progressions`**: a directory containing csv files, each file contains the [response variables](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) (and [parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) in each checkpoint (See Speed in [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) of each executed simulation. The information contained here could be used to recreate and analyze the [Graph Panels](https://github.com/robertour/cultural-simulations/wiki/G.-Graphs-and-Status-Bar) in any statistical software that accepts csv files. The csv file name consist of an internal unique identifier (a numeric sequence), an identifier of the used model, and the rows and columns of the simulation. 

* **`simulations`**: a  directory containint the final state of the each executed simulation. This files can be opened with `File->Load Simulation State` to visualize the state at the end of the execution. More importantly, this files, can be used to build experimental designs in which the effects of different events are compared against the same set of simulation states (see  [I. Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or [J. Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface))

* **`results.csv`**: a csv file that collects all the [response variables](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) and [parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) at the end of the simulation. The results.csv file name could vary if an id is used in the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface)

Apart from this directories, the resultset directories


recursivity when directory is an input




====

destroyed_institutions
stateless
apostates
removed_institutions
removed_traits
converted_institutions
converted_traits
invaders
casualties


////////////
epoch	
generation	
iteration

energy	

cultures
biggest_cluster	
full_sim

pos_sim	
siz_sim	
bel_sim	

neumann_cultures
biggest_neumann_culture
neumann_full_sim

neumann_pos_sim
neumann_siz_sim
neumann_bel_sim

institutions
biggest_institution
pixel_institution_similarity

alife 
foreign
pixel_similarity


destroyed_institutions
stateless
apostates
removed_institutions
removed_traits
converted_institutions
converted_traits
invaders
casualties



