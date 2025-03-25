No Man's Land depends on **[Mixed Litter](https://modrinth.com/mod/mixed-litter)**, a library mod that allows the creation of variants for any mob in Minecraft. 
For more information, visit its **[wiki](https://modrinth.com/mod/mixed-litter)**.

As such, we add variants for a lot of vanilla mobs with the addition of new variant types for our mobs.

## List of Current Variants ::
Mob Variants and where they spawn are determined by set condition and biome tags, listed below each mob. Variants without any set conditions are referred to as **Default Variants**, and are listed before any specific variants. 

### Bee

| Variant Type | Biome Tags (contained in #nomansland:x) | Biomes                                                                            |
| ------------ | --------------------------------------- | --------------------------------------------------------------------------------- |
| Bumblebee    | `#nomansland:spawns_bumblebees`         | `minecraft:flower_forest`, `minecraft:sunflower_plains`, `minecraft:cherry_grove` |

### Chicken

#### Default Variants
- Beige
- Brown

| Variant Type | Condition Tags                      | Biome Tags                                                                    |
| ------------ | ----------------------------------- | ----------------------------------------------------------------------------- |
| Black        | `#nomansland:spawns_black_chickens` | `#c:is_spooky`                                                                |
| Wild         | `#nomansland:spawns_wild_chickens`  | `#c:is_jungle`, `#c:is_lush`                                                  |