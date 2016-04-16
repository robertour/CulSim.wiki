### Single Events

The Event panels show the events that can executed inside the simulation.

![Event Panels]()

An event depend on a distribution that will select which agents or institutions in the grids will be affected. The events can be configured with the Configure Button ![Configure Event Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/configure.png) of each Event Panel (See Configure Events).  For now, it is easier if you just assume a uniform distribution of the event accross institutions or events. There are six event panels in total, although the first three panels group two similar types of events each.

* **Institutional structure removal** groups two types of events that affects the associations between agents and institutions:

 * **Apostasy**: A group of agents abandon their institution. Internally, this agents are assigned their own institution with empty traits. The distribution of the event affects the agents.

 * **Destruction**: a group on institutions are destroyed, and the agents that belonged to them are assigned their own institution with empty traits. The distribution of the event affects the institutions.

* **Institutional content removal** groups two types of events that removes traits in the institutions:

 * **Partial**: Some traits are removed from a group of institutions. The distribution of the event affects the traits.

 * **Full**: All traits are removed from a group of institutions. The distribution of the event affects all the traits of the insitution.

* **Institutional conversion** groups two types of events that instroduces foreigner (invader) traits in the institutions. This invader trait is new in the population and different from any of the existing traits at the beginning of the simulation:

 * **Partial**: Some traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects some traits of the institutions.

 * **Full**: All traits from some institutions are converted towards a foreigner (invader) trait. The distribution of the event affects all the traits of the institutions.

* **Invasion**:

* **Genocide**:

* **Parameter Change Event**:


### Configure Events



### Composed Events

