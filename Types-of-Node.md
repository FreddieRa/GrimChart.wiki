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

This works out the probability *per* dice from the roll connected to it. This can be thought of as 10 single d6 rolls. This can only follow a `Roll` node or another `IF Each`node. It is created by:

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

```
[roll, 2d6, Spell]  
 --TRUE--> [if each, >=, 5] 
    --TRUE--> [if each, >=, 8] 
        --TRUE--> [damage, 2]
        --FALSE`--> [damage, 1]
```

This works because the `FALSE` output from 8 comes after the `TRUE` output from 5, so it must be greater than 5, but less than 8. If you are doing this chaining, you must not use an opposite operator. So `>=` followed by `>=` is fine, or even `>` followed by `=`, but you can't do `>` followed by `<`. If you want this effect, use `>` followed by `>=` and take the `FALSE` output.

Yes that sentence is confusing, but I hope the gist of it makes sense.

# IF Total

# Damage

# Result