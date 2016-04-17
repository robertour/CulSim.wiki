The Graphs Panel and Status Bar display values of the responses variables. The Graph Panels shows how the normalized response variable progresses over time whereas the Status Bar displays the absolute values of the current and the saved state.

#### Graph Panels

There are seven Graph Panels, each of them display up to 3 response variables, distinguised by 3 different colors: (1) blue, (2) red and (3) green.

![Graph Panels](https://raw.githubusercontent.com/robertour/cultural-simulations/master/wiki/)

The response variables are always normalized in order to be displayed in the same graph. The following list enumerate the graphs with the corresponding response variables that they display; the graph panel is identified by its title in the top of each graph. See [F. Response variables](https://github.com/robertour/cultural-simulations/wiki/F.-Response-variables) for details of each of the response variable

| Graph Title     | Blue                        | Red                      | Green                      |
| --------------- |:---------------------------:|:------------------------:|:--------------------------:|
| *Energy*        | Energy                      |                          | Pixel similarity           |
| *Cultures*      | Cultures                    | Biggest Culture          | Full similarity            |
| *Neumann*       | Neumann Cultures            | Neumann Biggest Culture  | Neumann Full similarity    |
| *Culture's Sim* | Position Similarity         | Size Similarity          | Traits Similarity          |
| *Neumann's Sim* | Neumann Position Similarity | Neumann Size Similarity  | Neumann Traits Similarity  |
| *Institutions*  | Institutions                | Biggest Institution      | Institution Similarity     |
| *Pixels*        | Alife                       | Foreign                  |                            |

Each graph panel also display the corresponding normalized values on the top-left with the associated colors. If you hover over this values, a toolt tip text will display the response variables according to their colors.

#### Stats Bar

The Status Bar on the bottom display most of the initializaton parameters and response variables of the saved (first line indicated with `S:`) and current states (second line indicated with `C:`) of the simulation. Starting from the left, there is a lot of initials that need to be interpreted in order to understand which response variable it refers to.


| Initials                  | Response Variable      |
| ------------------------- | -----------------------|
| `S`\|`C`                  | (S)aved or (C)urrent state |
| `E1`\|`E2`\|`E3`\|`Inst.` | Identifier of the model, see [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters) |
| `R`|`S`                   | (R)andom or (S)tatic (non-random) initialization, see [B. Initial Parameters](https://github.com/robertour/cultural-simulations/wiki/B.-Initial-Parameters)
| `#x#(#)`                  | Rows x Columns (Radius), e.g. 32x32(6) |
| `F/T`                     | Features / Traits |
| `M/S`                     | Mutation / Selection error |
| `a/a'`                    | Institutional Influence / Agent Loyalty |
| `D/P`                     | Democracy / Propaganda |
| `@ #/#/#                  | Epoch / Generation / Iteration |
| `E`                       | Energy |
| `PS`                      | Pixel Similarity |
| `Cultures:#/#/#=#*#*#`    | Cultures / Biggest Culture / Full Similarity = Position Similarity * Size Similarity * Traits similarity |
| `Neumann's:#/#/#=#*#*#`   | Neuman Cultures / Neuman Biggest Culture / Neuman Full Similarity = Neuman Position Similarity * Neuman Size Similarity * Neuman Traits similarity |

Based model(Random(R) or Static (S)) RowsxColumns(Radius): Features/Traits:F/T | Mutation/Sel. Error:M/S | "Inst. Influence/Agent Loyalty:a/a\' | Democracy/Propaganda:D/P @ Epoch" 
				+ "|Generation (Energy: E | Cultures: total/"
				+ "biggest/similarity="
				+ "position similarity*"
				+ "size similarity*"
				+ "beliefs similarity | " 
				+ "Neumann's: total/"
				+ "biggest/similarity="
				+ "position similarity*"
				+ "size similarity*"
				+ "beliefs similarity | " 
				+ "Institutions: total/"
				+ "biggest/pixel_institution_similarity | " 
				+ "Pixel: foreigners/alife/similarity)";



