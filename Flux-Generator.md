![Flux Generator side texture](https://raw.githubusercontent.com/Szewek/Flux/master/src/main/resources/assets/flux/textures/block/fluxgen_2.png)

**Flux Generator** is a machine generating energy by burning fuel and using catalysts, hot and cold fluids. It can generate from 40 F/t (configurable) up to 8000 F/t at best. It sends energy to neighbor energy tiles at a rate of 40000 F per 3 ticks.

Each item and fluid has its own factor and usage value. Check the [FluxGenRecipes class](https://github.com/Szewek/Flux/blob/master/src/main/java/szewek/flux/recipe/FluxGenRecipes.java#L83) for a detailed view of these values.

## Catalysts
Catalysts are items used for multiplying energy output.

## Hot fluids
Hot fluids make fuel burn longer. Currently only Lava is used.

## Cold fluids
Cold fluids make Flux Generator use fuel quicker. Currently only Water is used.