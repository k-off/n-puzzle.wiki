# Evaluation sheet

## Preliminary checks

- There is something in the git repository
- The "author" file is present and valid
- The Makefile, if required, is present and has the required rules
- If the project is coded in C, the Norm has to be respected, the Norminette being considered the reference
- If program quits unexpectedly at any time of evaluation, the session must be stopped immediately and an appropriate flag must be selected

If one of these requirements is not respected, evaluation stops here.

`Yes` `No`

## Actually running the program

### Output correctness
There is an output required by the subject, which is:

- Complexity in time
- Complexity in size
- Number of moves from initial state to solution
- Ordered sequence of states that make up the solution

Or, if the puzzle is unsolvable, it has to be displayed, and the program has to exit cleanly.
The solution has to be valid : Check that the program does not "cheat".
If the generator says the puzzle is solvable, then it IS solvable, so no excuses.

`Yes` `No`

### Bare-minimum time efficiency
The program is able to find a solution to a solvable 3-puzzle in under a few seconds. More than 10 seconds is unacceptable.

`Yes` `No`

## Search algorithm

### A* algorithm
The students implemented the A* algorithm or one of its variants (B*, IDA*, etc ...) AND are able to explain it comprehensibly.

`Yes` `No`

### Heuristics
The students let the user choose between at least 3 (relevant) heuristic functions AND are able to explain how their heuristics work AND are able to explain why their heuristics are admissible.

`Yes` `No`

## Data structures

### Open set
The students have implemented their "open" set with a relevant data structure.
- A priority queue (i.e a queue that gives you the high-priority elements first, here "high-priority" means "low-cost"), or another container that allows for immediate retrieval of the lowest-cost item, is worth 5
- A map/dict/hash of (cost) -> (node list) is worth 3
- Another container with a kind of mechanism to easily find the highest priority element is worth 2
- Any other container, such as list/vector/etc ... is worth 0
Also, the students must be able to explain the relevance of their choice. If they can not, this is worth 0

`Rate it from 0 (failed) through 5 (excellent)`

### Closed set
The students have implemented their "closed" set with a relevant data structure.
- A container that easily allows to check whether a node currently is in the set or not is worth 5
- Any other container, such as list/vector/etc ... is worth 0
Also, the students must be able to explain the relevance of their choice. If they can not, this is worth 0

`Rate it from 0 (failed) through 5 (excellent)`

## Bonus part

### Greedy search
The students have implemented an option to do a greedy search and are able to explain it.

`Yes` `No`

### Uniform cost
The students have implemented an option to do a uniform-cost search and are able to explain it.

`Yes` `No`

### Other interesting bonuses
The students have implemented other interesting bonuses. 1 point per identifiable bonus feature that you deem relevant and/or interesting.

`Rate it from 0 (failed) through 5 (excellent)`

## Conclusion

### Flags
`Ok` `Empty Work` `Incomplete Work` `No Author File` `Invalid Compilation` `Norme` `Cheat` `Crash`
