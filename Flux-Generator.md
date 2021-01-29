![Flux Generator side texture](https://raw.githubusercontent.com/Szewek/Flux/master/src/main/resources/assets/flux/textures/block/fluxgen_2.png)

**Flux Generator** is a machine generating energy by burning fuel and using catalysts, hot and cold fluids. It can generate from 40 F/t (configurable) up to 8000 F/t or even more. It sends energy to neighbor energy tiles at a rate of 40000 F per 3 ticks.

## Item values
Each item and fluid has its own factor and usage value. Check the [directory](https://github.com/Szewek/Flux/tree/master/src/main/resources/data/flux/values/fluxgen) for a detailed view of these values. Flux only reads these 3 files for each resource pack.

Adding new items with values works like item tags. You can add your own Flux Generator values to a resource pack (or include it in a mod).

Item values can be saved in two forms:
- A number – Assigns a value for 1 item (or 1 mB of fluid)
- An array of 2 numbers – Assigns a value (first number) for specified amount (second number) of items (or mB of fluid)

### Catalysts
[Catalysts](https://github.com/Szewek/Flux/blob/master/src/main/resources/data/flux/values/fluxgen/catalyst.json) are items used for multiplying energy output.

### Hot fluids
[Hot fluids](https://github.com/Szewek/Flux/blob/master/src/main/resources/data/flux/values/fluxgen/hot.json) make fuel burn longer. Currently only Lava is used.

### Cold fluids
~Cold fluids make Flux Generator use fuel quicker.~ [Cold fluids](https://github.com/Szewek/Flux/blob/master/src/main/resources/data/flux/values/fluxgen/cold.json) speed up whole operation (energy production and fuel burning). Currently only Water is used.