# Workshop machinery

| Machine | How to run it | What to check if it stalls |
| --- | --- | --- |
| Steam furnace | Give it furnace fuel and ordinary smelting inputs. The three lanes process independently. Steam accelerates heating; it does not replace fuel. | Fuel, heat, recipe and room in each output. |
| Rock crusher | Supply steam and an MMDLib crushing input. The rated operation takes 125 processing ticks at 150 mB steam per tick. | The actual crushing recipe, free output and sustained steam. |
| Steam still | Pipe in a fluid with a Power Advantage distilling recipe and supply steam. The built-in oil recipe is 2 mB crude to 1 mB refined. | A valid fluid, enough steam to start, room in the output tank and the recipe timer. |
| Steam pump | Supply steam above an accessible pool. It extends a downward shaft and collects whole source buckets through a bounded search of loaded blocks. | Shaft clearance, a reachable source and enough room for a whole bucket. |

The still spends 150 mB steam and the recipe input when an operation begins. It saves its progress and pending output. If checking persistence, isolate the still and record both tanks, not just the progress bar.

Screens use MMDLib. Hover fluid gauges to identify the tanks. Use compatible fluid containers and sided item handlers to move stock; a neighboring machine can reject a transfer if it is on the wrong side or has the wrong fluid.

[Steam machine sources](https://github.com/MinecraftModDevelopmentMods/SteamAdvantage3/tree/3.0.1.121012%2BNeo/src/main/java/zone/moddev/mc/SteamAdvantage/machines) | [Distilling recipes](https://github.com/MinecraftModDevelopmentMods/PowerAdvantageRevived/blob/3.1.2.121012%2BNeo/docs/distillation.md)
