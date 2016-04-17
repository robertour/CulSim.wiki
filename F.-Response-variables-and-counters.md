The simulation keep record of a big amount of response variables that are used in several parts:

* **Graph Panels** that shows the progresssion of the response variables (See (Graph Panels and Status Bar)[] )

* **Status Bar** that display the exct values of the response variables of the current and saved state (See (Graph Panels and Status Bar)[] )

* **Output Files** that contains the values for the progression of the simulation according to the checkpoints (controlled by the speed) and the final results of the simulation. 

Here is a comprehensive list of the simulation response variables and counters.

##### Simulation counters:

 * **Epoch**: an epoch passes each time the current state of the simulation is saved to memory (with the Save State button ![Save State Button](![Save State](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png)) or into a file (`File -> Save Simulation State`)

 * **Generation**: It is the total number of iterations of all epochs.

 * **Iteration**: The current interation in the current epoch.

##### Simulation response variables:

 * **Energy**: It is an abstract response variable that meassures how culturally different are agents compared to their immediate neighboors. Each agent compare its cultural vector with its adyacent neighbors; then the energy counts each time there is a different trait among them. For normalization purposes, the maximum value that a simulation could have is given by the adyancent features (`((Rows*(Rows-1)+(Columns*(Columns-1))*Features`).

 * **Pixel Similarity**:

##### Cultural measurements:

This measurement involves calculations that are made with cultures. Two agents belong to the same **culture** if they are adyacent neighbors (immediate top, left, right, bottom neighboor) and they share the same traits in their cultural vector.

 * **Cultures**: Number of cultures in the system. 

 * **Biggest culture**: The culture that contains most of the agents.

 * **Cultural similarities**: The current cultures of the simulation can always be compared with the cultures of last saved state of the simulation, either by the Save State Button ![Save State Button](https://github.com/robertour/cultural-simulations/blob/master/src/simulator/img/flag-yellow.png), or by saving them in a file (`File -> Save Simulation State`). They are several ways of comparing two cultural states. 

  * **Position similarity**: First, the average centers of all the cultures in the current and saved simulation states are calculated (and normalized according to the total rows and columns in the world grid). Second, each center of the cultures of the current simulation state is matched with the nearest center in the cultures of the saved simulation state. Third, the inverse difference (i.e. `1 - difference`) between these two centers is added to the similarity. Fourth, the second and third steps are repeated in the other direction, from the saved state to the current state. Fifth, the similarity is normalized dividing by the amount of cultures on both the current and the saved state.

  * **Size similarity**: First, the size (amount of agents that belong to a culture) of all the cultures in the current and saved simulation states are calculated (and normalized according to the total agents in the world). Second, each size of the cultures of the current simulation state is matched with the most similar size in the cultures of the saved simulation state. Third, the inverse difference (`1 - difference`) between these two sizes are added to the similarity. Fourth, the second and third steps are repeated in the other direction, from the saved state to the current state. Fifth, the similarity is normalized dividing by the amount of cultures on both the current and the saved state.

  * **Traits similarity**: First, the cultural vectors (amount of agents that belong to a culture) of all the cultures in the current and saved simulation states are stored in lists. Second, each cultural vector of the cultures of the current simulation state is matched with the most similar cultural vector (the one that has more traits in common) in the cultures of the saved simulation state. Third, the similarity between these two cultural vectors is calculated and normalized dividing by the number of features that the vectors have, and then added to the similarity. Fourth, the second and third steps are repeated in the other direction, from the saved state to the current state. Fifth, the similarity is normalized dividing by the amount of cultures on both the current and the saved state.

  * **Full similarity**: This similarity meassurement combines the previous three into one. First, the position, size and cultural vectors of all the cultures in the current and saved simulation states are calculated. Second, each culture in the current simulation is match with the most similar culture in all these three criteria; this similarity between the three values (position, size  and cultural traits) is calculated by multiplying each individual similarity. Third, the similarity of the match cultures are added to the full similarity. Fourth, the second and third steps are repeated in the other direction, from the saved state to the current state. Fifth, the similarity is normalized dividing by the amount of cultures on both the current and the saved state.

##### Von Neumann Cultural measurements:

This set of responses variables are equivalent to the cultural measurements with the difference that the definition of a culture changes: tywo agents belong to the same **Neumann culture ** if they are von Neumann neighboors (of the same radius that the simulation uses, See [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)), and they share the same traits in their cultural vector. When the radius is bigger than the cultures can contain members that are visually apart, but near of each other. All the following responses use the same definition as their analogous responses in the previous section:

 * **Neumann Cultures**

 * **Neumann Biggest culture**

 * **Neumann Cultural similarities**

  * **Neumann Position similarity**

  * **Neumann Size similarity**

  * **Neumann Traits similarity**

  * **Neumann Full similarity**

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




. The progression of this response variables are shown in the Graph Panels and the current values of the current state and saved state (See Grap)