## Topological constraints (connection diagram)
### Definition

Topological constraints are graphically represented by the connection diagram [1]: an undirected graph G<sub>C</sub> = (V, E) whose vertices V<sub>G<sub>C</sub></sub> = C depict the set of individual assembly components C = {c<sub>1</sub>, c<sub>2</sub>, ..., c<sub>n</sub>}, and whose edges E<sub>G<sub>C</sub></sub> &SubsetEqual; { {x, y} | x, y &isinv; C &wedge; x &NotElement; y } represent the (mechanical) connections between these components.

A subassembly can be viewed as a subgraph G<sub>S</sub> = (V, E) from the connection diagram G<sub>C</sub> where V<sub>G<sub>S</sub></sub> &SubsetEqual; V<sub>G<sub>C</sub></sub> and E<sub>G<sub>S</sub></sub> &SubsetEqual; E<sub>G<sub>C</sub></sub> , and is **topologically feasible** if its graph G<sub>S</sub> is connected: &forall;v &isinv; V<sub>G<sub>S</sub></sub>: &delta;(v) > 0, with &delta;(v) being the degree of vertex v. For instance, the subgraph composed of the ball pen's cap and button is disconnected, consequently their subassembly is topologically unfeasible.

## Geometrical constraints (obstruction diagrams)

## Technical constraints

## References
[1] Bourjault, A., 1984, Contribution à une approche méthodologique de l’assemblage automatisé: elaboration automatique des séquences opératoires (Contribution to a systematic approach of automatic assembly: automatic generation of task sequences). Ph.D. Thesis, Besançon, France: Université de Franche-Comté, (in French).
