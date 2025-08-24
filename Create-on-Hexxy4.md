## Foreword
Dear budding magitech, 

as you probably know, there was much dust to be pardoned during the slimming down of mods for hexxy4's pack. It wasn't even *amethyst* dust!

to be short, there was a lot of discussion and deliberation on whether or not to keep Create; we decided to leave it up to a vote. 
that vote concluded in favor of keeping create, while heavily nerfing its automation capability. this page will not go into detail on *why* create was under such scrutiny, that's in scope for a page other than this one. here you'll find the practical guide for playing with our changes.

keep in mind that we're still in the broad strokes of the nerf, and we err on the side of disabling first, and reenabling later. it's much easier to reenable a block or recipe, because adding it back in doesn't break people's builds like disabling after launch would.

## So, What was Nerfed / Kept in?
the full crafttweaker script can be found [here](https://github.com/ChloeTax/hexxy4/blob/main/scripts/create_begone.zs), but the synopsis is this: 
- most "crafting stations" were disabled in favor of using hex-based item processing. 
  - this includes pressing, sawing, crushing, milling, fan processing, assembly, mixing, and mechanical crafting. 
- things crafted only by these recipe types are provided instead by custom recipes.
  - if we missed something, please make an issue!
- crafting stations that have no use will be left obtainable for decoration purposes.

## What'll I use Instead?
create's lessened influence means fewer things need to be automated. but that's not to say you won't need any automation, as much as we all love to make our factories! 
there're still resources to be gathered for building, food, and others, and it's just as possible as before. but where do we start?

### Factories
first and foremost, **Circles** have been greatly advanced in their capabilities using a number of optimizations offered by our very own Arco_Stickia, with added benefits via her circle-encircled addon, **Slate Works**.
- so-called "Loopers", spell circles that use directrices to repeat over already-ran slates, can be used for many a continuous farm. this 
gives an advantage over wisp's media leaking, and offers a nice in-world application similar to create factories.
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/936dc971-2051-4482-ac05-a8ca31298e59" />

- Cleric Impeti (which are the ones activated via redstone) are promising with the ability to be activated in your absence.

### Tanks & Pipes (Fluid Moving)
**Hexportation**'s conduits can handle item, fluid, and energy (the latter being unneeded/less needed) transport, and hex of course has ways to conjure them on the spot as needed.

### Deployers (Autonomous Clicking/Using/...)
**Hexical** and **Moves the Mind** both offer this, with MtM covering other player-based action as well (and notably having the innate capability to run while you're gone if handled properly. just be mindful of loaded chunks!)

### Fans (Smoking/Washing)
**Hexical** adds new smelting patterns which imitate smoking, blasting, and regular smelting recipes (with hexal adding a smelt spell as well). the **Hexical** Dye spell can restore most vanilla things to white, and where this fails (the dye spell may be able to adapt to cover them) the _Supplementaries Soap_ item may suffice.

### Block Renewability (Cobblestone processing tree)
Chloe has provided an interesting new solution to the pack via her custom **Sample Block** spell, which spawns a block in, costing only media. it picks which block to spawn based on the biome it's in, meaning you can use it in other dimensions! the probability data is supplied by Fabrication's block frequency export index.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/5b3c840d-28f6-40b6-9051-6374cfdd89c0" />
