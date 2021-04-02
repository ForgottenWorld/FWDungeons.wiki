## How do I script a dungeon?

You place files with extension _.dgs_ inside the dungeon's directory (i.e. PAPER_ROOT/plugins/FWDungeons/dungeons/dungeon_SOMENUMBER). You may use multiple files for the sake of tidiness. The name of the file does not matter as long as it has the aforementioned extension.

Scripts are parsed ahead of time every time configuration is loaded, this implies the engine can detect invalid syntax right away. There is currently no way to test or debug the scripts besides running the dungeon. 

You should be able to make changes to the scripts and use _/fwd reload_ to load the changes while the server is still running; however, if exceptions do occur, the integrity of the state of the plugin is no longer guaranteed, you might therefore need to perform a restart.

## Syntax and semantics

### Entry points

All code is written in blocks of some kind. Blocks are delimited by { curly braces }.

The outermost blocks you can use are called _entry points_. Right now, a single kind of entry point is supported:

    @TRIGGER("[TRIGGER LABEL]") {
        ...
    }

Where [TRIGGER LABEL] is the label of a trigger the effect of which shall be executed when the trigger activates. Double quotes are needed.

Instructions that don't open a block shall be followed by a semicolon (;), while the closing bracket of a block shall NEVER be followed by a semicolon. Available instructions include:

    exitDungeon;

This instruction concludes the dungeon after five seconds.

    fill("[ACTIVE AREA LABEL]", "[MATERIAL]" = "AIR");

Fills an Active Area with the specified material. If the material is omitted, the active area is emptied instead.

    combatObjective { ... }

Creates a new combat objective, i.e. several enemies are spawned and other code is executed once all are killed.

Enemies are spawned inside Spawn Areas. In order to define the spawn area, use:

    combatObjective {
        spawnArea("[SPAWN AREA LABEL]") {
            ...
        }
    }

And in order to spawn enemies:

    combatObjective {
        spawnArea("[SPAWN AREA LABEL]") {
            mythicMob("SkeletalKnight")
            mob("ZOMBIE", 4)
        }
    }

Here, mythicMob("[MOB NAME]", QUANTITY = 1) spawns a mob from MythicMobs, while mob("[MOB NAME]", QUANTITY = 1) spawns a vanilla mob. Quantity defaults to 1 if the argument is omitted.

We can also spawn enemies in multiple Spawn Areas at the same time by using

    combatObjective {
        spawnArea(...) {
            ...
        }
        spawnArea(...) {
            ...
        }
    }

In order to define what happens when all enemies are killed, we use

    combatObjective {
        ...   
        whenDone {
            ...
        }
    }

Inside the whenDone block, you can use the previously described instructions: You can fill or clear active areas, you can exit the dungeon or you can start a new combat objective (this is particularly useful if you want to create "waves" of enemies). You may never create entry points inside entry points.

Example of a full script:

<details>
<summary>Click to show</summary>

    @TRIGGER("room1") {
        combatObjective {
            spawnArea("room 1.1") {
                mythicMob("SkeletalKnight", 4);
            }
            spawnArea("room 1.2") {
                mythicMob("SkeletalKnight", 4);
            }
            whenDone {
                fill("room1");
            }
        }
    }

    @TRIGGER("room2") {
        combatObjective {
            spawnArea("room 2.1") {
                mythicMob("SkeletalKnight", 4);
            }
            whenDone {
                combatObjective {
                    spawnArea("room 2.2") {
                        mythicMob("SkeletalKnight", 4);
                    }
                    whenDone {
                        fill("room2");
                    }
                }
            }
        }
    }

    @TRIGGER("boss") {
        fill("boss", "STONE_BRICKS");
        combatObjective {
            spawnArea("boss") {
                mythicMob("SkeletalKnight");
            }
            whenDone {
                exitDungeon;
            }
        }
    }
</details>