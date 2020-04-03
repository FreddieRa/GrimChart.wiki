This is the first mode where nodes are added. To read more about the types of nodes and options that there are, visit [Types of Node](https://github.com/FreddieRa/GrimChart/wiki/Types-of-Node).

- After clicking, a box will come up. Type what you see highlighted.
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