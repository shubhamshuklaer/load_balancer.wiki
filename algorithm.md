# [Parallel Rotor Walks on Finite Graphs and Applications in Discrete Load Balancing](http://dl.acm.org/citation.cfm?id=2486178)
### D Prop (Load balancing using rotor router)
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
* The convergence time of a process is defined as the number of rounds required
to reach constant imbalance.
* In analyzing a discrete process, one usually obtains a bound on the
discrepancy between the continuous and the discrete process. At the convergence
time of the continuous process, the imbalance of the discrete process is at
most twice this discrepancy. Let discrepency be d and load at each node at
convergence time of continuous diffusion process be l. Then min value of load
at any node in case of discrete process will be l-d and max will be l+d. So
maximum imbalacnce will be 2d.
