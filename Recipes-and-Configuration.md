# Recipes and configuration

Steam Advantage has its **own** recipe mode, separate from Power Advantage Revived, in `config/steamadvantage-common.toml`.

| Mode | What changes |
| --- | --- |
| `NORMAL` | Regular governor and machine recipes, including the diamond-pickaxe drill alternative. |
| `TECH_PROGRESSION` | Gear-and-rod governor recipe. |
| `APOCALYPTIC` | Technical governor and crushing salvage recipes; no musket crafting recipe. |

Restart or reload server data after changing modes. If a recipe is absent in the expected mode, check its input tags. Common requirements include brass and steel ingots, lead nuggets, iron and copper plates, rods, gears and wire. The generic legacy sprocket ingredient is represented by `c:gears`.

The common config also controls musket availability, reload duration and damage, and oil burn duration. The oil boiler accepts the fluid tag `steamadvantage:boiler_fuels`, which includes optional common fuel, oil and biofuel tags. Pack authors can extend it. The still is different: it uses a Power Advantage distilling **recipe**, not the boiler fuel list.

[Recipe and config reference](https://github.com/MinecraftModDevelopmentMods/SteamAdvantage3/blob/3.0.1.121012%2BNeo/README.md#recipes-configuration-and-downstream-fluids) | [MMDLib screens](https://github.com/MinecraftModDevelopmentMods/SteamAdvantage3/blob/3.0.1.121012%2BNeo/docs/mmdlib-integration.md)
