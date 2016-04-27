The cultural panels show the progression of the cultures as the simulation advances. There is four panels in total, one representing the agents belief space, and the other three the institutions. The *Institutions including homophily Axelrod (1997) - Ulloa(2016)* model (See [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) is the only one that includes institutions, and therefore the only one that uses the four panels

![Cultural Panel](./img/CulturalPanels-CulturalPanels.png)

* **Cultural Space (top-left)**: Each agent is represented in its corresponding location in the World (grid). The color of the agent reflects its cultural vector, that is picked up according to the trait values. The default number of features (6) and traits (15 + 1 foreigner triat) (See [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)) have been selected in order to use the maximum spectrum of computer screen colors (i.e. 6 hexadecimal values), higher values might be missleading in terms of the shown colors. In general, they will provide an idea of the simulation state but the graph panels (See [Response Variables]()) are a more reliable way of supervising the sate.

* **Corresponding Institutional Cultural Space (top-right)**: Each agent belong to an institution, and this institution has a cultural vector. Therefore, an interesting way of represing this relationship between an agent and its institution is by showing the correspoinding color of the institutional's cultural vector instead of the agent's. Each agent is represented in its corresponding location in the World (grid), but instead of showing the color of its cultural vector, it shows the color the institution's cultural vector that the agent belongs to.

* **Institutions**: This panel show the institutions "location", and the color associated to its cultural vector. Internally, the institutions don't have a pre-defined "location", instead this "location" is calculated as the average position of all the agents that belong to it, so it locats in the average center.

* **Existent Institutions**: This panel just show the location (and not the color) of the existent institutions. It is useful in cases in which one culture is very dark or almost black which is the background of the **Institutions** panel, and therefore, it might not be possible to visualize the representation. The **Existent Institutions** make it easy to detect those institutions.

The text panel below the cultural panels report on important ocurrences in the simulation, e.g. initializations, errors, final states, etc.

![Cultural Panel](./img/CulturalPanels-Output.png)