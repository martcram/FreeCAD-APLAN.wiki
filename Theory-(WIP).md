## Topological constraints (connection diagram)
### Definition
Topological constraints are graphically represented by the connection diagram [1]: an undirected graph G<sub>C</sub> = (V, E) whose vertices V<sub>G<sub>C</sub></sub> = C depict the set of individual assembly components C = {c<sub>1</sub>, c<sub>2</sub>, ..., c<sub>n</sub>}, and whose edges E<sub>G<sub>C</sub></sub> &SubsetEqual; { {x, y} | x, y &isinv; C &wedge; x &NotElement; y } represent the (mechanical) connections between these components.

A subassembly can be viewed as a subgraph G<sub>S</sub> = (V, E) from the connection diagram G<sub>C</sub> where V<sub>G<sub>S</sub></sub> &SubsetEqual; V<sub>G<sub>C</sub></sub> and E<sub>G<sub>S</sub></sub> &SubsetEqual; E<sub>G<sub>C</sub></sub> , and is **topologically feasible** if its graph G<sub>S</sub> is connected: &forall;v &isinv; V<sub>G<sub>S</sub></sub>: &delta;(v) > 0, with &delta;(v) being the degree of vertex v. For instance, the subgraph composed of the ball pen's cap and button is disconnected, consequently their subassembly is topologically unfeasible.

## Geometrical constraints (obstruction diagrams)
### Definition
A (dis)assembly operation along a certain direction is **geometrically constrained** when a component’s movement is obstructed by other components. Identifying these geometric constraints is important to avoid deadlocks: a situation wherein further assembly is halted in case undoing previous assembly operations is prohibited. 

These geometric constraints are derived from the product’s obstruction diagrams [2]: directed graphs G<sub>O</sub> = (V, E) whose vertices correspond to the assembly’s individual components V<sub>G<sub>O</sub></sub> = C, and whose directed edges E<sub>G<sub>O</sub></sub> &SubsetEqual; { (x, y) | (x, y) &isinv; C^2 &wedge; x &NotElement; y } point to the components y that block the parent component x when disassembled along the related direction. For instance, the ball pen's head is obstructed by the cap when disassembled along the positive x-axis. Obstruction diagrams are constructed along the three positive Cartesian directions; those along the opposite directions are these graphs' transposes, e.g. G<sub>O</sub><sup>X-</sup> = (G<sub>O</sub><sup>X+</sup>)<sup>T</sup>.

## Technical constraints
### Definition
There may exist some undesired operations from a technical perspective due to the product’s structure, physical properties, or the absence of certain tools [2]. 

These cases are handled by incorporating suitable technical constraints when generating the assembly plan, which are represented by the pairs T &SubsetEqual; { (R<sub>1</sub>, R<sub>2</sub>) | R<sub>1</sub> &SubsetEqual; C &wedge; R<sub>2</sub> &isinv; C &wedge; R<sub>2</sub> &NotElement; R<sub>1</sub> } such that subassembly S &SubsetEqual; C is **technically infeasible** if &exist;(R<sub>1</sub>, R<sub>2</sub>) &isinv; T : R<sub>1</sub> &SubsetEqual; S &wedge; R<sub>2</sub> &NotElement; S. The ball pen is technically constrained by preventing the insertion of the ink into its cartridge before the head is mounted.

## References
[1] A. Bourjault, “Contribution à une approche méthodologique de l’assemblage automatisé: élaboration automatique des séquences opératoires,” Ph.D. dissertation, Faculty of Science and Technology, Université de Franche-Comté, Besançon, France, Nov. 1984.

[2] A. J. D. Lambert and S. M. Gupta, _Disassembly modeling for assembly, maintenance, reuse, and recycling_, ser. The St. Lucie Press series on resource management. CRC Press, 2005.
