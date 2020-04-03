There are two modes involving adding connections: 

- [Mode 2: Adding `TRUE` Connections](#mode-2-adding-true-connections)
- [Mode 3: Adding `FALSE` Connections](#mode-3-adding-false-connections)

Both of these modes work by first clicking on one node, and then another. A directed connection will be made from the first node to the second. Ensure all of the connections are the correct way round or things will not work.

# Mode 2: Adding `TRUE` Connections

This connections is used both as the `TRUE` output from an `IF Each` of `IF Total` node, but also as the connection between everything else.

It is the default connection to be used from a `Roll` to an `IF`, from a `Damage` to a `Damage`, and from a `Damage` to a `Result`. Anywhere where the nodes must be linked but probability doesn't come into it, use a `TRUE` connection.

# Mode 3: Adding `FALSE` Connections

On the contrary, the `FALSE` connection is only to be used in the explicit case of a `FALSE` output from an `IF Each` of `IF Total` node.