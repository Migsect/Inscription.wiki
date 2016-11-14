## Base Configuration
### loggingLevel

This can configured to the following values: `OFF`, `SEVERE`, `WARNING`, `INFO`, `FINE`, `FINER`, `FINEST`, and `ALL` (see [Java Levels](https://docs.oracle.com/javase/7/docs/api/java/util/logging/Level.html)).  Each of these values will change the granularity of logging the plugin outputs to the console.  By default this will be set to `INFO` since the lower options (Fine, Finer, Finest) are used for debugging.

### placement-tracking

This is a list of materials to be tracked by the plugin to prevent experience farming.

## Example Config
```
loggingLevel: info
placement-tracking:
- STONE
- ENDER_STONE
- NETHERRACK
- SAND
- SANDSTONE
- DIRT
- GRASS
- GRAVEL
- CLAY
- HARDENED_CLAY
- STAINED_CLAY
- LOG
- LOG_2
- COAL_ORE
- IRON_ORE
- GOLD_ORE
- REDSTONE_ORE
- GLOWING_REDSTONE_ORE
- LAPIS_ORE
- QUARTZ_ORE
- DIAMOND_ORE
```