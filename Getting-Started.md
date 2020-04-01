# Getting Started

Welcome to the wonderful world of GrimChart. By the end of this page you should be able to implement a basic roll and calculate the probability, before diving into some of the more complicated setups. While this may look like a lot of work, you will see after reading it and experimenting yourself that it's actually pretty quick to get up and running.

We're going to be implementing the roll that you get when clicking on "Load Example", which for reference is:

```
10 Shots at BS 3+, re-rolling 1's, wounding on 3's, against a 5+ armour save.
```

- [Getting Started](#getting-started)
  - [To Hit](#to-hit)
  - [Creating Conditions (IF nodes)](#creating-conditions-if-nodes)
  - [Adding Connections](#adding-connections)
  - [Moving Nodes](#moving-nodes)
  - [To Wound](#to-wound)
  - [Deleting Nodes and Connections](#deleting-nodes-and-connections)
  - [Armour Save](#armour-save)
  - [Damage](#damage)
  - [Result](#result)
  - [Calculating](#calculating)
  - [Re-rolling](#re-rolling)
  - [The Final Step](#the-final-step)
  - [Conclusion](#conclusion)

## To Hit

Starting from the beginning, we need the node that begins it all: the roll. Make sure you're in "Add Node" mode by pressing 1 (this can be seen in the top left corner).

We're then going to click where we want the node, and in the box that comes up, type:

`roll, 10d6, To hit`

The first part indicates the type of node we want, in this case `roll`. The next part indicates how many dice we want and of what type, and the last part is the name that will show up. 

This order is what you would actually say if you were describing the roll, so should be fairly easy to remember.

![Step 1](./Images/Step1.png)

## Creating Conditions (IF nodes)

Next, we need to make sure that we're only hitting on 3+. So again in "Add Node" mode, we're going to click beneath the node we just added and type:

`if each, >=, 3`

Again, the first part is the type. There are two options: `if each` and `if total`. In this case, we want to "test" each dice individually to see if it's above the hit threshold, so we want `if each`. 

Next it's the operator that we're using. 3+ means greater than or equal to 3, so we use the mathematical/programming symbol `>=`. All of the other alternatives are listen in [this]() wiki page. 

The final bit is the number we're testing against, in this case 3.

## Adding Connections

We're now going to link those two, to signify that the test should follow the roll. This is done by being in mode 2 (simply press the "2" key), "Add TRUE connection". This will make more sense in a little bit, but when we just want to link nodes, we'll use the `TRUE` connection.

In mode 2, click first on the `To hit` node, and then on the `IF Each` node. A green arrow should appear between them.

![Step 2](./Images/Step2.png)

## Moving Nodes

If at any point you want to move nodes around, press "4" to enter "Move Node" mode, and click and drag a node. The arrows will move automatically.

## To Wound

We're going to do the re-rolling at the end, so for now, go back into mode 1 and click beneath the `IF Each` node, and type:

`roll, 1d6, To wound`

Again, we want a `roll` node, so that's the first part, but this time we're only rolling 1 dice. This is because this dice will be rolled *for each dice* that "passes" the test above. If for every hit you got two wound dice, this would be `2d6` instead. 

Note that even for a single dice `1d6` is required instead of `d6`.

We're going to do the same as last time and add a `TRUE` connection from the `IF Each` node to the `To wound` node. This time it should be clear why a `TRUE` node is required, since we're only rolling to wound if the dice was 3+.

![Step 3](./Images/Step3.png)

## Deleting Nodes and Connections

Also know that if at any step you enter the wrong thing, you can delete a node by going to mode 7 and clicking on the node. You can also delete a connection by going to mode 6, and click on the "from" node and the to "to" node.

Next we'll add an identical test to the one before since we're wounding on 3's too. So make sure you're in mode 1, click beneath the previous node and type:

`if each, >=, 3`

And once again, add a `TRUE` connection from the `To wound` to the `IF Each` below it.

![Step 4](./Images/Step4.png)

## Armour Save

Now we need to add in the armour save. This is a single roll for each wound taken, so again, in mode 1, click and type:

`roll, 1d6, Armour save`

Add a `TRUE` connection from the `IF Each` above to this node.

![Step 5](./Images/Step5.png)

We said before that the armour save was 5+, so we're going to click and type;

`if each, >=, 5`

Adding a `TRUE` connection from the `roll` node above.

![Step 6](./Images/Step6.png)

## Damage

Now for something new. If the armour save fails, we're going to do 1 damage. So add a node and type:

`damage, 1`

The first part indicates the type, here `Damage`, and the next part indicates the amount. This can also be "1d3", "2d3", "1d6", etc.

This only happens if the armour save fails, so go into mode 3 to add a `FALSE` connection from the `IF Each` to the `Damage` node in exactly the same was as a `TRUE` node. Click on the "from" node and then the "to" node.

![Step 7](./Images/Step7.png)

## Result

Finally (before adding the re-roll) we want to be able to see the *average* damage that we would be doing from all of our initial shots.

So add a node, and type:

`result`

Nothing will show in this node for now, that's fine.

Add a `TRUE` connection from the `Damage` node to the `Result` node.

![Step 8](./Images/Step8.png)

## Calculating

What we have now is a perfectly valid sequence. It has a number of rolls and conditions, ending in a damage and result node.

As such, you can press "0" or click the "Calculate" button in the top left. If you've done everything correctly, the probabilities should all appear coming off the `IF Each` nodes, and `Result` node should read: 

`Result: 2.96;`

![Step 9](./Images/Step9.png)

## Re-rolling

It's now time to add in the re-rolling 1's to hit. When this is done we can compare with what we got in the step before to see how much of a difference this really makes.

First we need to go back up to the initial `IF Each` node after the hit roll, and add a new `IF Each` to follow on. Type:

`if each, =, 1`

(To the programmers: I'm sorry it's not "==")

We're going to connect this with a `FALSE` connection from the first `>= 3` node, since for it to be equal to 1, it cannot be greater than or equal to 3.

![Step 10](./Images/Step10.png)

Since it is a re-roll after all, we then need the roll itself, so add a new node and type:

`roll, 1d6, To hit`

Add a `TRUE` connection from the node above.

![Step 11](./Images/Step11.png)

We now need to make sure that the re-roll was actually successful, so add a new node beneath and type:

`if each, >=, 3`

Add a `TRUE` connection from the node above.

![Step 12](./Images/Step12.png)

## The Final Step

The last thing we need to do is plug the re-roll into the wound roll. A `Roll` node can have multiple inputs so that you don't need to redo the entire section again, so we very simply just take the `TRUE` connection from the `IF Each` node we just made and connect it to the `To Wound` roll.

![Step 13](./Images/Step13.png)

Now when we press "0" or the "Calculate", we should see the re-roll take effect, and increase the average damage we're doing:

![Step 14](./Images/Step14.png)

## Conclusion

So there we go, after getting the hang of adding nodes and connections, it's actually very quick to create this sort of example, and this shows you the probabilities at every step. As an exercise, try changing it to re-rolling all failed its, or doing more damage if the wound roll is a 6. Press the "Load Example 2" button to see an example of this in action, and browse the wiki for more information on particular nodes.

If something isn't working, feel free to contact me via the email on the website: <a href="GrimChart@mail.com">GrimChart@mail.com</a>.