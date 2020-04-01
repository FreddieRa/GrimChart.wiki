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

# IF Total

# Damage

# Result