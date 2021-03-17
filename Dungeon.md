## What is a Dungeon?

In the context of FWDungeons, a dungeon is a transferable set of descriptors of the dungeon's geometric properties and gameplay elements.

While a dungeon contains information about its physical dimensions, it is not bound to any particular location in a world, nor can it be joined by players. Instead, a dungeon can be instantiated at multiple locations, with every instance running independently from the others. These instances can be joined by separate parties of players.


## Basic dungeon descriptors

### ID
Every dungeon has an ID. This is mostly used to reference the dungeon in commands.

### NAME
Printable name of the dungeon.

### DESCRIPTION
Printable short description of the dungeon.

### DIFFICULTY
Either easy, medium or hard. This serves no practical purpose, it's purely informative.

### MIN/MAX PLAYERS
The minimum and maximum number of players necessary to start the instance.

### POINTS
The amount of points granted for completing the dungeon on the EasyRanking leaderboard, if applicable.

### BOX
The cuboid containing the dungeon. It must contain every block in the dungeon, but it doesn't need to exactly match the dungeon. Making it a bit larger is fine.

### STARTING LOCATION
A set of coordinates within the dungeon's box that defines the location players spawn at.


## Dungeon sub-elements

### INTERACTIVE REGIONS
See [[section|Interactive Region]]

### CHESTS
One can define any amount of chests. Each individual chest is configurable with an item table which defines what items can spawn in it (with weighed odds). The amount of items that spawn in the chest is randomly chosen from a configurable range.