The command line offers the same functionality that the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode), but it is meant to be used in servers without any graphical user interface, or just those who prefer the keyboard over clicking. Once the learning curve is over, it is just the fastest way to interact with the Cultural Simulator. It is also more flexible than the [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode) as the user doesn't need to create the configuration files (instead the main input is a csv file or [results folder](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files)), or event files (instead the languange are parsed from the parameters in the command line).

In order to use the command line, you have to open a terminar and go to the directory that contains the `culsim.jar`, a Java executable. You can execute this file directly with `java -jar culsim.jar $ARGS`, but you will also find two executables, `culsim.bat` for Windows and `culsim.sh` for Unix/Linux (and iOS but not tested). If no arguments (`$ARGS`) are provided, then the Graphical User Interface will appear. As with the  [Batch Mode](https://github.com/robertour/cultural-simulations/wiki/I.-Batch-Mode), the are two general tests that can be performed with the Command Line:

##### 1. Testing convergence states of simulations (From a csv file):

In order to test the convergen state of simulation configuration, you need to execute the following command:

    ./culsim -id sample_experiment -ef sample.csv 

The `-id` parameter is optional; it sets a name for the results folder and final results file (See [H. Output Files](https://github.com/robertour/cultural-simulations/wiki/H.-Output-Files)) that are stored in the workspace folder automatically created in the same directory that contains the `culsim.jar`.

The `-ef` parameter indicates the csv file that contains the configurations of the simulations that are going to be executed. The file `sample.csv` is provided in the same folder as an example (the two rows are equivalent except for the institutional influence), and here is a description of all its columns (parameters) of the simulation that corresponds to the [Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) (with the exception of `REPETITIONS` that indicates the number of times the configuration will be repeated):

| CSV Column| [Parameter](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) |
| --- | --- |
| `REPETIONS` | Repetitions |
| `MODEL` | Model |
| `RANDOM_INITIALIZATION` | Random initialization |
| `ITERATIONS` | Iterations |
| `SPEED` | Speed |
| `BUFFER_SIZE` | Buffer size |
| `ROWS` | Rows |
| `COLS` | Columns |
| `RADIUS` | Radius |
| `FEATURES` | Features |
| `TRAITS` | Traits |
| `MUTATION` | Mutation |
| `SELECTION_ERROR` | Selection error |
| `INST_INFLUENCE` | Institutional influence |
| `AGENT_LOYALTY` | Agent loyalty |
| `DEMOCRACY` | Democracy |
| `PROPAGANDA` | Propaganda |

##### 2. Testing the effect of an event in simulation sets (From Results Folder):

