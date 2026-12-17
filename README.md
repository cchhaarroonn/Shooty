# Shooty

**A bow practice arena for Minecraft servers** · Java · Spigot

A player joins a world, picks up a bow and shoots a zombie. When the zombie dies, the plugin picks a new position inside the configured bounds and spawns the next target. The world folder name doubles as the arena ID.

## Build a practice server

The Maven compiler configuration targets Java 17 and the project depends on the Spigot 1.8.8 snapshot API. Use a dedicated test server compatible with the compiled bytecode. The API version alone does not guarantee runtime compatibility.

1. With JDK 17 and Maven installed, run `mvn clean package` from the repository root.
2. Copy the newly built `target/Shooty-1.0.jar` into the server's `plugins/` directory and restart it.
3. Load a flat arena world. In the example below its folder is called `range`.

## Configure the arena

Stand in the arena world when running each command. The plugin reads your current position, so move to the appropriate edge before recording each limit.

| Command | Position to record | Permission |
| --- | --- | --- |
| `/asetspawn` | Player entry point and viewing direction | `shooty.setspawn` |
| `/asetborder minx` and `/asetborder maxx` | Opposite X edges | `shooty.setborder` |
| `/asetborder minz` and `/asetborder maxz` | Opposite Z edges | `shooty.setborder` |
| `/asetborder height` | Target spawn elevation | `shooty.setborder` |

Keep the minimum below the maximum on both axes. Leave the spawn area clear at the recorded height.

## Join and play

| Command | Effect | Permission |
| --- | --- | --- |
| `/ajoin range` | Enter the loaded world named range | `shooty.join` |
| `/aspawn` | Return to the arena spawn | `shooty.spawn` |
| `/abow` | Receive a bow | `shooty.bow` |
| `/aammo` | Receive arrows | `shooty.ammo` |

For a lobby sign, put **[JOIN ARENA]** on line one and the exact world folder name on line two.

![Example arena sign](https://user-images.githubusercontent.com/90192366/169647867-31982553-9098-454a-baea-427fb9a7ef6d.png)

## Check the game loop

Join from the lobby and confirm the spawn direction. Shoot a zombie, then check that the replacement appears inside the rectangle. Repeat near each edge. If the arena stays empty, check the world name, recorded height and whether the world allows hostile mobs.

## Implementation notes

Start in **Shooty.java** for command registration and the damage, death and spawn listeners. **SetBorder.java** and **SetSpawn.java** write world-specific configuration. The listeners also affect player damage, combustion and entity spawning, so isolate the plugin from normal survival gameplay.
