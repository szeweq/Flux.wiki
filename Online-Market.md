![Online Market side texture](https://raw.githubusercontent.com/Szewek/Flux/master/src/main/resources/assets/flux/textures/block/online_market.png)

**Online Market** shows every villagers' trades available in 32-block radius. You can trade with this block. It uses 200 RF per scan (can be configured in `onlineMarketEnergyUsage` field in Flux config file).

## Important notes (things will change)
- Offers are updated only if there is enough energy, otherwise no offers are displayed
- Every offer traded in a block affects villagers in some unexpected way
- Offers in block do not give experience to villagers
- If a villager with trades dies, all their offers stay in Online Market
