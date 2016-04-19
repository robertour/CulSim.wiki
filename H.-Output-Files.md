The Cultural Simulator graphical interfaces use a workspace directory, which is the directory that will contain the results directories. In the case of the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface), the results will be stored in the folder where the command is executed. 

An execution could be composed by one simulation which is the case when the main controls of the simulation are used (See [C. Control the simulation](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation)), or by several simulations (either repetitions of the same or different configurations) which is the common case when the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface) are used. In either case, the output structure inside a result folder is the same.

When using the [main interface](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation) or the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode), the results folder name is **`results`**, however if there is already a folder with that name then a number is added after the name, e.g. **`results0`**. This happens quite often, so you will always find the results of your last execution in the folder with the highest number after the results.

The following is the structure inside a result folder regardless if it was generated with the [main interface](https://github.com/robertour/cultural-simulations/wiki/C.-Control-the-simulation), the [batch mode interface](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [command line interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface):

* **`progressions`**: a directory containing csv files, each file contains the [response variables](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) (and [parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) in each checkpoint (See Speed in [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) of each executed simulation. The information contained here could be used to recreate and analyze the [Graph Panels](https://github.com/robertour/cultural-simulations/wiki/G.-Graphs-and-Status-Bar) in any statistical software that accepts csv files. The csv file name consist of an internal unique identifier (a numeric sequence), an identifier of the used model, and the rows and columns of the simulation. 

* **`simulations`**: a  directory containint the final state of the each executed simulation. This files can be opened with `File->Load Simulation State` to visualize the state at the end of the execution. More importantly, this files, can be used to build experimental designs in which the effects of different events are compared against the same set of simulation states (see  [I. Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or [J. Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface))

* Results file (**`results.csv`**): a csv file that collects all the [response variables](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) and [parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) at the end of the simulation. The `results.csv` file name will vary if an id is used in the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface)

* **`events.txt`**: a forlder that contains a description of the executed [events](https://github.com/robertour/cultural-simulations/wiki/D.-Events) inside the simulation when the [Batch Mode ](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface)) are used.

Apart from the results directory (and its internal structure), another directory, called **`resultset`**, is generated in the workspace. This directory will contain a copy of the **`results.csv`** file, adding the folder name to the file name (e.g. `results0-results.csv`). When several experiments are executed, the resultset directory will contain all the results files, which is practical when you want to open the results in a statistical tool or you simply want to take (zip, send, or backup) the main results all together. This basically avoids going to each result folder to collect the results.

When the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) or the [Command Line Interface](https://github.com/robertour/cultural-simulations/wiki/J.-Command-Line-Interface) are used to execute simulations from a results directory (e.g. to execute two different types of [Events](https://github.com/robertour/cultural-simulations/wiki/D.-Events) in the same simulation state sets), then the input folder that contains the **`simulations`** folder becomes the workspace folder. From there, all the previous rules of the internarl structure remain valid.

The following tables shows the names of the column of the csv files, i.e. the result file and the files contained in the `progression` folder.

###### Identifiers and timestamps:

| Column    | Description |
| --------- | --- |
| `id`        | Unique identifier for a simulation inside an experiment |
| `timestamp` | The timestamp where this line was printed |
| `duration`  | The diferrence between the current timestamp and when the experiment was started|

###### Parameters of the simulation

| Column    | [Parameter](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) |
| --------- | --- |
| `model` | Model |
| `random_initialization` | Random initialization |
| `iterations` | Interations |
| `speed` | Speed |
| `rows` | Rows |
| `cols` | Columns |
| `radius` | Radius |
| `features` | Features |
| `traits` | Traits |
| `mutation` | Mutation |
| `selection_error` | Selection Error |
| `institutional_influence` | Influence |
| `agent_loyalty` | Loyalty |
| `democracy` | Democracy |
| `propaganda` | Propaganda |

###### Simulation counters

| Column    | [Simulation counter](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `epoch` | Epoch |
| `generation` | Generation |
| `iteration` | Iteration |

###### Simulation measurements

| Column    | [Simulation measurement](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `energy` | Energy |
| `pixel_similarity` | Pixel Similarity |

###### Cultural measurements

| Column    | [Cultural meassurement](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `cultures` | Cultures |
| `biggest_culture` | Biggest Culture |
| `full_sim` | Full similarity |
| `pos_sim` | Position similarity |
| `size_sim` | Size similarity |
| `traits_sim` | Traits similarity |

###### Von Neumann cultural measurements

| Column    | [Von Neumann cultural meassurement](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `neumann_cultures` | Neumann cultures |
| `biggest_neumann_culture` | Neumann biggest culture |
| `neumann_full_sim` | Full similarity |
| `neumann_pos_sim` | Position similarity |
| `neumann_size_sim` | Size similarity |
| `neumann_traits_sim` | Traits similarity |

###### Institutional measurements

| Column    | [Institutional measurement](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `institutions` | Institutions |
| `biggest_institution` | Biggest institution |
| `institution_similarity` | Institution similarity |

###### Event-related measurements

| Column    | [Event-related measurement](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) |
| --------- | --- |
| `alife` | Alife |
| `foreign` | Foreign |
| `destroyed_institutions` | Destroyed Institutions |
| `stateless` | Stateless |
| `apostates` | Apostates |
| `removed_institutions` | Removed institutions |
| `removed_traits` | Removed traits |
| `converted_institutions` | Converted institutions |
| `converted_traits` | Converted traits |
| `invaders` | Invaders |
| `casualties` | Casualties |

