In order to change the initial configuration of the simulation, you can click in `Simulation -> Parameters`, and adjust the parameters that are explained below the image:

![Initial Parameters](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Initial-Parameters.png)

* **Model:** The selector allows you to select the basic model implementation that will be used in the simulation.There are 4 models available:

  * *Homophily (Axelrod, 1997) including mutation and selection error - Experiment 1, Flache(2011):* This implementation is based on (Axelrod, 1997) where homophily, the principle that "like attracts like", is used to decide which agent can influence another. This model also includes two noise sources: mutation, where individual traits can change randomly (Klemm, 2003), and selection error, where individual can make a judgment error regarding the homophily of its neighbors (Flache, 2011). This model is equivalent to the model used in Experiment 1 of Flache (2011).

  * *Institutions including homophily Axelrod (1997) - Ulloa(2016):* This implementation is based on the previous; it cointains homophily, mutation and selection error, but also it introduces institutions. An institution can influence the agents that belong to it by making them keep the traits that are equivalent to the institution's traits. The table below (taken from the [original publication](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0153334#pone-0153334-t002)) introduces all the rules that this model includes.

![Initial Parameters](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Initial-Table.png)

* **Iterations**: An iteration has passed when all agents have had on average on opportunity of interaction. First, it is on average, because the agent that initiates the possible interaction is picked randomly, so not necessarily all agents will be participating each turn. Second, it is just an opportunity because the interaction might not happen because of several reasons, e.g. the agents were not very similar so the homophily rule avoided the interaction, or simply there was a selection error.

* **Speed**: This is the number of iterations that occur between **checkpoints**; *lower values causes the simulation to end later, but (and because) updates the simulation more often*. Several important things happens during **checkpoints**: (1) results are calculated from the current state of the simulation, (2) the current response variables are sent to the results files, (3) *the interface is updated with the current results*, and (4) the simulation checks for current queued events and execute them, if any. It is called **speed** because it affects how fast the simulation will take since the calculation of the results is costly. The events are calculted always in a checkpoint because, in this way, we can make sure they are visualized properly in the interface. 

* ** Buffer Size**: It controls the size of the file buffer sizes. A larger buffer size makes the simulation more efficient, but the waiting times to check intermidiate results in files slower. Sometimes, it is an important parameter when it comes to the batch mode.

- ROWS: # of rows of the world
- COLS:  # of columns of the world
- FEATURES: # of characteristics of the culture. Each feature represents a possible dimension of the culture, e.g. music
- TRAITS: # of possible values of the culture. Each trait represent a possible value for a feature, e.g. rock
- **ALPHA:**  institutional influence, if applies
- **ALPHA_PRIME:** agent loyalty, if applies
- **FREQ_PROC:** inverse frequency of an institutional process (either propaganda or democracy)
- **FREQ_PROC2:** inverse frequency of a propaganda process that applies just when democracy is presence (EXPERIMENT F).
- MUTATION: probability of a random change in the agent's vector after an interaction
- SELECTION_ERROR: probability of making a mistake in the selection of the agent with which the interaction will be performed



