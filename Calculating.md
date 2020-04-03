This is the step that actually works out all of the probabilities involved in the tree.

This is not Monte-Carlo or simulation based, it's all done by multiplying probabilities from given distributions, so you will get the same answer every time. 

Calculating can either be done by pressing "0" or clicking the "Calculate" button.

This will only work if there is a `Result` node in the tree, since it will try and work out the probability of the result node, and then bubble up, working out all of the probabilities above it.

This also means that if a node is not in a path from the result node to the initial roll node, it will not be calculated.

# Example

In the second case, the re-roll is never actually applied, since there is no connection to the "To Wound" roll, and so that branch is not calculated unnecessarily.


## First Case
![Necessary Branch](./Images/NecessaryBranch.png)

## Second Case

![Unnecessary Branch](./Images/UnneccesaryBranch.png)


