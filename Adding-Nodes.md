This is the first mode where nodes are added. To read more about the types of nodes and options that there are, visit [Types of Node](https://github.com/FreddieRa/GrimChart/wiki/Types-of-Node).

There are two ways of adding nodes:

- [Drag / Duplicate](#drag--duplicate)
- [Typing](#typing)

# Drag / Duplicate

While in Mode 1, if you click and drag on a node it will duplicate it. There are 6 nodes at the side of the screen pre-made so they can act as "default" nodes. Simply drag one of them to the right spot and it will generate a new node of that type. Then simply edit them with Mode 5 to fit exactly what you need.

# Typing

Alternatively, you can click on an empty part of the screen. After clicking, a box will come up. Type what you see highlighted to create a node of that type.
- Roll: `roll, XdX, [Name]`
	 - e.g. "roll, 5d6, To Hit"
- IF Total: `if total, [Operator], [Target]`
	 - Viable operators: <, <=, =, >=, >
	 - e.g. "if total, >=, 8"
- IF Each: `if each, [Operator], [Target]`
	 - Viable operators: <, <=, =, >=, >
	 - e.g. "if each, =, 1"
- Damage: `damage, [Number] or XdX, [Mortal Wounds]`
	 - e.g. "damage, 3, mw", "damage, 1d3", "damage, 2d3, mw"
	 - Even if a single it must be "1d3" and not just "d3".
	 - If you want mortal wounds, type `mw` as the last parameter.
- Result: `result`
	 - That is all