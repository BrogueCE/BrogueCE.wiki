WIP: This page should give an overview of the concepts and processes used in the implementation of Brogue.

## Dungeon

The dungeon is made up of 40 levels. Each level of the dungeon is made up of a fixed-size grid of cells. Each cell is made up of

* four layers of terrain tiles: dungeon, surface, liquid, and gas
* an optional creature
* an optional item

A cell has metadata describing e.g. whether it is visible, whether it has been discovered, etc. Terrain tiles only have metadata associated with their type, and none for their specific cells.

## Creatures

All inhabitants of the dungeon are creatures, including the player. Non-player creatures are called monsters.

Visibility is determined with the following definitions. A creature is

* *revealed* when it is entranced, telepathically linked, or the player has telepathy (i.e. its position is known when out of sight);
* *hidden* when it is submerged, invisible and not in gas, or dormant;
* *seen* when it is not hidden and either on a visible cell or is revealed (i.e. it has an entry in the sidebar)

The player is always seen.

## Control flow

A lot of Brogue's control flow is handled by function call nesting; some functions return values or set global variables which alter the control flow in the caller. UI code is often mixed with game behaviour code.

At a general level, Brogue runs like this, nesting going downwards:

1. main in platform/platformdependent.c (entry point)
1. gameLoop of the current brogueConsole struct, defined in platform/
1. rogueMain in RogueMain.c
1. mainBrogueJunction in MainMenu.c (essentially the main menu button behaviours)
1. (Assuming a game was started) mainInputLoop in IO.c (creates/reads brogueEvents)
1. executeEvent in RogueMain.c
1. ... further calls based on the event type ...
