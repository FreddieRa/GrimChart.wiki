There are 5 types of node: 
- [Roll](#roll)
- [IF Each](#if-each)
- [IF Total](#if-total)
- [Damage](#damage)
- [Result](#result)


# Roll

This is what every roll structure must start with unsurprisingly. It follows the creation format:

`roll, XdX, [NAME]`

For example: "roll, 2d6, Smite"

This should only output `TRUE` connections, but can take a number of connections (for example, a wound roll can take input from a successful IF node after hit roll AND an IF node after a successful re-roll).

When editing you can change the name, and both the number and type of dice.

# IF Each

This works out the probability *per* dice from the roll connected to it. This can be thought of as 10 single d6 rolls. This can only follow a `Roll` node or another `IF Each` node. It is created by:

`if each, [OPERATOR], [TARGET]`

e.g. "if each, >=, 4" for BS 4+

The valid operators are:
 - <
 - <=
 - =
 - \>=
 - \> 

Note: The "if" when creating is not actually required, it just helps readability. As such, `each, >=, 4` is also acceptable.

The reason these can be chained is so you can reduce the number of nodes required. For example, if you're dealing with a spell that passes on a 5, but does more damage on an 8, it would look like:

![Example](https://raw.githubusercontent.com/wiki/FreddieRa/GrimChart/Images/IfEachExample.png)

This works because the `FALSE` output from 8 comes after the `TRUE` output from 5, so it must be greater than 5, but less than 8. If you are doing this chaining, you must not use an opposite operator. So `>=` followed by `>=` is fine, or even `>` followed by `=`, but you can't do `>` followed by `<`. If you want this effect, use `>` followed by `>=` and take the `FALSE` output.

Yes that sentence is confusing, but I hope the gist of it makes sense.

# IF Total

In many ways identical to `IF Each` (same operators, same idea of chaining, can only follow a `Roll` or `IF Total` node), the key difference is this one deals with the total of roll. So for 2d6, it would add together the result (it's probability based not simulation based, so instead it uses the a 2d6 distribution as opposed to a repeated 1d6 distribution.)

It's made by:

`if total, [OPERATOR], [TARGET]`

e.g. `if total, >=, 11` for a spell with warp charge 11

As said before, it has operators identical to `IF Each`.

The same complicated reasoning about how you can chain them applies too. So you can check if the total is > 8, then > 11, but not > 8 then < 10.

# Damage

This is the node used to indicate how much damage a successful roll actually does. This isn't where the average is calculated, this is still on a per-shot basis.

It's created by:

`damage, [AMOUNT]`

e.g. `damage, 2`,  `damage, 1d3`

Both numbers and dice rolls are valid. Like before, `1d3` is required instead of `d3`.

This can only come from an `IF Each`, `IF Total`, or `Damage` node, and can only connect to a `Damage` or a `Result` node.

Note that if a `Damage` node has multiple `Damage` inputs, it will be counted for each input. Therefore if you want +1 damage to 2 alternative rolls, you can just create a `damage, 1` node that both of those `Damage` nodes plug into, and connect the output to a `Result` nodes.

# Result

This is the final node in a given tree. For `Calculate` to work, there must be a result node at the end. It will take all of the given damage inputs and calculate the average based on the probabilities and the number of dice that were thrown at the very beginning.

It's created by:

`result`

That's it.

It cannot have any outputs, and its only inputs should be `TRUE` connections from `Damage` nodes.