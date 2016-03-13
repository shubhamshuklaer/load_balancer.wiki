# D Prop (Load balancing using rotor router)
* The rotor at each node consists of 2d(d is the degree of that node) states
from 0 to 2d-1 where 0 to d-1 points to neighbors and rest to itself.
* Because of this in every round a node keeps half of the tokens and distribute
the other half. Rotor direction at the start of round is continued from the
previous round.
* Once every token is assigned, the actual load transfer is performed at the
end of the round synchronously.
 * discrepancy is the maximum difference between the corresponding load
 distribution entries between an algorithm and the continuous diffusion process
 over all nodes and all rounds.
* The discrepancy with RW(2) is O((log n)^1.5) for hyper-cube.
