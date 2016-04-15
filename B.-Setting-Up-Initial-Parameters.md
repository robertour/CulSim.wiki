In order to change the initial configuration of the simulation, you can click in `Simulation -> Parameters`, and adjust the parameters.

![Initial Parameters](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Initial-Parameters.png)

Following is a description of each of this parameters and tool tip text area available by placing the mouse on top of the elements of the screen.

* **Model:** The selector allows you to select the basic model implementation that will be used in the simulation.There are 4 models available:

  * *Homophily (Axelrod, 1997) including mutation and selection error - Experiment 1, Flache(2011):* This implementation is based on (Axelrod, 1997) where homophily, the principle that "like attracts like", is used to decide which agent can influence another. This model also includes two noise sources: mutation, where individual traits can change randomly (Klemm, 2003), and selection error, where individual can make a judgment error regarding the homophily of its neighbors (Flache, 2011). This model is equivalent to the model used in Experiment 1 of Flache (2011).

  * *Institutions including homophily Axelrod (1997) - Ulloa(2016):* This implementation is based on the previous; it cointains homophily, mutation and selection error, but also it introduces institutions. An institution can influence the agents that belong to it by making them keep the traits that are equivalent to the institution's traits. The table below (taken from the [original publication](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0153334#pone-0153334-t002)) introduces all the rules that this model includes.

![Initial Parameters](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Initial-Table.png)




