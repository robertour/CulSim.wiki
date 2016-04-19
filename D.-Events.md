### Single Events

The Event Panels control the events that can executed inside the simulation. Some events are applied to agents, and others to institutions. if any (See **Model** in [Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)). A final type of event is applied directly to the parameters of the simulation, **Parameter Change Event**. When the Execute Event Button ![Execute Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/arrow-right.png) is executed, the events are added to an internal queue of events that will be executed during the next checkpoint (See speed in [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)).

![Event Panels](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Events-EventPanels.png)

An event depend on a distribution that will select which agents or institutions in the grids will be affected (except for the **Parameter Change Event** that affects parameters of the simulation). The events can be configured with the Configure Button ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png) of each Event Panel (See Configure Events).  For now, it is easier if you just assume a uniform distribution of the event accross institutions or events. There are six event panels in total, although the first three panels group two similar types of events each.

* **Institutional structure removal** groups two types of events that affects the associations between agents and institutions:

 * **Apostasy**: A group of agents abandon their institution. Internally, this agents are assigned their own institution with empty traits. The distribution of the event affects the agents.

 * **Destruction**: a group on institutions are destroyed, and the agents that belonged to them are assigned their own institution with empty traits. The distribution of the event affects the institutions.

* **Institutional content removal** groups two types of events that removes traits in the institutions:

 * **Partial**: Some traits are removed from a group of institutions. The distribution of the event affects the traits. When a **Non Probablistic Distribution** (see Configure Events Section) is used for this event, then there is no different between this event (**Partial**) and the next (**Full**).

 * **Full**: All traits are removed from a group of institutions. The distribution of the event affects all the traits of the insitution.

* **Institutional conversion** groups two types of events that instroduces foreigner (invader) traits in the institutions. This invader trait is new in the population and different from any of the existing traits at the beginning of the simulation:

 * **Partial**: Some traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects some traits of the institutions. When a **Non Probablistic Distribution** (see Configure Events Section) is used for this event, then there is no different between this event (**Partial**) and the next (**Full**).

 * **Full**: All traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects all the traits of the institutions.

* **Invasion**: A group of invaders (foreigners) agents is introduced into the simulation (in positions where are currently occupied by other agents). This group of foreigners contain only foreigner traits in their cultural vectors, and all of them belong to the same foreigner institution. The distribution of the event selects the agents that will be replaced by invaders.

* **Genocide**: A group of agents is killed in the population. To represent this, all traits of the simulation are replaces with a dead trait. The distribution of the event selects the agents that will be killed.

* **Parameter Change Event**: This event doesn't affect agents or institutions directly. Instead, it can change many of the parameters of the simulation that were initially set in `Simulation -> Parameters`. (See Configure Events Section)

### Configure Events

The configuration of each event appears in blue letters in each Event Panel. 

![Event Panel](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Events-EventPanel.png)

This configuration can be changed, by clicking in the Configure Event Button  ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png). Each event that affects institutions or agent will have a corresponding Event Distribution Panel, in which the distribution is configured

![Event Distribution Panel](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Events-DistributionPanel.png)

Changing the configuration for an event consist (except for **Parameter Change Event**) in adjusting the distribution in which the event is allocated in the grid. In general, the distribution will indicate which agents or institutions are affected by the event. There are four types of distribution implemented, the first two are probabilistic and the last two are deterministic.

* **Probabilistic Distributions**: This distribution uses a probabilistic function to assign a probability to each agent or institution, this probability is used to decide whether the event affects that particular agent or institution. 

 * **Uniform Distribution**: It assignes the same probability to all agents are institutions. The only parameter in this distribution is the probability of an event occuring to an agent or insititution.

 * **Aprox. Normal Distribution**: It assignes probabilities to each agent or institution according to the normal distribution. The agent in the center of the distribution receives a probability of 1.0, and the other agents receive a probability depending on the distance of this center. The first two parameters indicated in which row and column the distribution will be centered (use -1 to select the row and column randomly), and the third parameter the standard deviation to indicated how much the event spreads from its center.

* **Non Probabilistic Distributions**: This distributions select the agents or institution that will be affected by the event. The event will ocurr with probability 1.0 to the agents or institutions selected. When a Non Probabilistic Distribution is used for the **Institution Content Remove** and **Institution Conversion** then there is no difference between the **Partial** and **Full** version of their events. 

 * **Neumann**: This distribution uses von Neuman neighborhoods of distance r to distribute the events to select the agents or institutions that will be affected by the event.  The first two parameters indicated in which row and column the neighborhood will be centered (use -1 to select the row and column randomly), and the third parameter indicate the radius of the neighborhood that indicate how long the event spreads from its center.

 * **Rectangular**:  This distribution uses two coordinates (given in rows and colums) to define a rectangle in the grid. The institutions or agents that fall into this rectangle are the ones that will be affected by the event. The first two parameters indicate the first coordinate of the rectangle, and the last two parameters the second coordinate of the rectangle.

#### Parameter Change Event

A special case for the configuration of events is the **Parameter Change Event**. The configuration of this event consist in simply selecting the new parameters that we want apply to the simulation. When the Configure Event button ![Configure Event Button]() for this event is pressed, the following dialog is shown:

![Parameter Change Dialog](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Events-ParameterChangeDialog.png)

It is possible to change most of the parameters that were set in the initial parameters set up (See [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) except for those that involves changes in static data structures (arrays) such as the size of the grid, the cultural vector, or the neighbors. 

### Composed Events

You can create combination of events with the Add Event Button ![Add Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/list-add.png). The events are added in the Event Set:

![Event Set](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/Events-EventSet.png)

The order in which the events are added sometimes matters, for example, a genocide after an invasion will kill some of the invaders, but this would no happen if the invasion comes after the genocide. It is also posible to add two events of the same type. This is useful to, for example, simulate an invasion occuring on two different locations of the grid. You can start a new event set by cleaning the list with the Clean Event Set Button ![Clean Event Set Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/edit-clear-list.png)

The composed events can be saved or loaded to files with the ![Save Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/document-save.png) and ![Load Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/document-open.png). In this way, you can apply the same event to different simulation states or configurations. Moreover, saved events are essential when it becomes to the use of the Batch Mode (See Batch Mode)