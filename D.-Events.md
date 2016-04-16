### Single Events

The Event panels show the events that can executed inside the simulation.

![Event Panels]()

An event depend on a distribution that will select which agents or institutions in the grids will be affected (except for the **Parameter Change Event** that affects parameters of the simulation). The events can be configured with the Configure Button ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png) of each Event Panel (See Configure Events).  For now, it is easier if you just assume a uniform distribution of the event accross institutions or events. There are six event panels in total, although the first three panels group two similar types of events each.

* **Institutional structure removal** groups two types of events that affects the associations between agents and institutions:

 * **Apostasy**: A group of agents abandon their institution. Internally, this agents are assigned their own institution with empty traits. The distribution of the event affects the agents.

 * **Destruction**: a group on institutions are destroyed, and the agents that belonged to them are assigned their own institution with empty traits. The distribution of the event affects the institutions.

* **Institutional content removal** groups two types of events that removes traits in the institutions:

 * **Partial**: Some traits are removed from a group of institutions. The distribution of the event affects the traits.

 * **Full**: All traits are removed from a group of institutions. The distribution of the event affects all the traits of the insitution.

* **Institutional conversion** groups two types of events that instroduces foreigner (invader) traits in the institutions. This invader trait is new in the population and different from any of the existing traits at the beginning of the simulation:

 * **Partial**: Some traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects some traits of the institutions.

 * **Full**: All traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects all the traits of the institutions.

* **Invasion**: A group of invaders (foreigners) agents is introduced into the simulation (in positions where are currently occupied by other agents). This group of foreigners contain only foreigner traits in their cultural vectors, and all of them belong to the same foreigner institution. The distribution of the event selects the agents that will be replaced by invaders.

* **Genocide**: A group of agents is killed in the population. To represent this, all traits of the simulation are replaces with a dead trait. The distribution of the event selects the agents that will be killed.

* **Parameter Change Event**: This event doesn't affect agents or institutions directly. Instead, it can change many of the parameters of the simulation that were initially set in `Simulation -> Parameters`. (See Configure Events Section)

### Configure Events

The configuration of each event appears in blue letters in each Event Panel. 

[Event Panel]()

This configuration can be changed, by clicking in the Configure Event Button  ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png). 

[Event Distributions]()

Changing the configuration for an event consist (except for **Parameter Change Event**) in adjusting the distribution in which the event is allocated in the grid. In general, the distribution will indicate which agents or institutions are affected by the event. There are four types of distribution implemented, the first two are probabilistic and the last two are deterministic.

* **Probabilistic Distributions**: This distribution uses a probabilistic function to assign a probability to each agent or institution, this probability is used to decide whether the event affects that particular agent or institution. 

 * **Uniform Distribution**: It assignes the same probability to all agents are institutions. The only parameter in this distribution is the probability of an event occuring to an agent or insititution.

 * **Aprox. Normal Distribution**: It assignes probabilities to each agent or institution according to the normal distribution. The agent in the center of the distribution receives a probability of 1.0, and the other agents receive a probability depending on the distance of this center. The first two parameters indicated in which row and column the distribution will be centered, and the second parameter the standard deviation to indicated how much will the event spread from its center.



### Composed Events

