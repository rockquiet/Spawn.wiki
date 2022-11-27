# Options

### `fall-damage`

**Default value**: `false`

**Description**: Toggle if the player receives fall damage on teleport

### `teleport-on-join`

**Default value**: `false`

**Description**: Teleports the player to spawn when joining the server

### `teleport-on-first-join`

**Default value**: `false`

**Description**: Teleports the player to spawn when joining the server for the first time

* * *

### `teleport-cooldown`

**Default value**: `10` (Seconds) -> disable this feature by setting it to `0`

**Description**: How long the player has to wait before teleporting to spawn again

* * *

### `teleport-delay`

**Default value**: `3` (Seconds) -> disable this feature by setting it to `0`

**Description**: How long the player has to wait before being teleported to spawn

### `cancel-on-move`

**Default value**: `true`

**Description**: Toggle if the teleport should be canceled if the player moves

* * *

### `teleport-out-of-void`

**Default value**: `false`

**Description**: Teleports the player to spawn when falling into the void

### `void-check-height`

**Default value**: `-64`

**Description**: The height at which the player gets teleported out of the void

* * *

### `teleport-on-respawn`

**Default value**: `false`

**Description**: Teleports the player to spawn on death

### `ignore-bed-spawn`

**Default value**: `false`

**Description**: Toggle if the bed spawn-point of the player should be ignored

* * *

### `particle`

**Default value**: `PORTAL`

**Description**: Which particles to spawn on teleport

**Particles**: [Latest Versions](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html) / [1.8](https://hub.spigotmc.org/nexus/service/local/repositories/snapshots/archive/org/spigotmc/spigot-api/1.8.8-R0.1-SNAPSHOT/spigot-api-1.8.8-R0.1-20160221.082514-43-javadoc.jar/!/org/bukkit/Effect.html)

### `particle-amount`

**Default value**: `40` -\> disable this feature by setting it to `-1`

**Description**: The number of particles which get used

* * *

### `sound`

**Default value**: `ENTITY_ENDERMAN_TELEPORT`

**Description**: Which sound to play on teleport

**Sounds**: [1.8 - 1.19](https://www.andre601.ch/Spigot-Sounds/sounds/)

### `sound-volume`

**Default value**: `1.0` -\> disable this feature by setting it to `0.0`

**Description**: The volume of the sound

### `sound-pitch`

**Default value**: `1.0`

**Description**: The pitch of the sound

* * *

# Messages

Basic formatting with `&` codes is supported.

Any message can be disabled by setting it to `''`.