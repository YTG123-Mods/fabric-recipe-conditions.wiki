This page will show you how to use custom conditions, the Json format and more.

## The Json Format
A `conditions` array may be added to any recipe that `RecipeManager` loads (which includes all normal vanilla recipe types).

In the following example I shall use the `minecraft:crafting_shaped` recipe type for all the demonstration, but all vanilla recipe types work.

### The Start
We begin with a basic recipe. Let's make a recipe that takes in 3 `minecraft:diamonds`s in one row and outputs 1 `minecraft:beacon`:
```json
{
    "type": "minecraft:crafting_shaped",
    "pattern": [
        "DDD"
    ],
    "key": {
        "D": {
            "item": "minecraft:diamond"
        }
    },
    "result": {
        "item": "minecraft:beacon",
        "count": 1
    }
}
```
This is a fairly basic crafting recipe and if you don't understand it you should check out [this Minecraft Wiki page](https://minecraft.gamepedia.com/Recipe#crafting_shaped).

### Adding Conditions
Fabric Recipe Conditions has a few built-in conditions, including checking for a loaded mod and checking if a certain identifier is registered (all current vanilla registries, at the time of writing).

So, here's how we do it. Let's take our previous example and add a `conditions` array:
```json
{
    "type": "minecraft:crafting_shaped",
    "pattern": [
        "DDD"
    ],
    "key": {
        "D": {
            "item": "minecraft:diamond"
        }
    },
    "result": {
        "item": "minecraft:beacon",
        "count": 1
    },
    "conditions": [

    ]
}
```
(To reduce page size, from now on I will use `...`s)

As you can see, the `conditions` array is empty. It will have no function.

```json5
{
    // ...
    "conditions": [
        {

        }
    ]
}
```
In a `conditions` array, at least one of the Json objects inside have to match in order for the recipe to load (Effectively performing an `OR` operation).

We will use the `recipeconditions:mod_loaded` built-in condition to only load the recipe if the mod `campanion` is loaded:
```json5
{
    // ...
    "conditions": [
        {
            "recipeconditions:mod_loaded": "campanion"
        }
    ]
}
```

Inside a condition object (`{}`), *all* entries have to match in order for the object to match (Effectively performing an `AND` operation). That means that we can have multiple conditions:
```json5
{
    // ...
    "conditions": [
        {
            "recipeconditions:mod_loaded": "campanion",
            "recipeconditions:item_registered": "proton:bluest_ice"
        }
    ]
}
```
For the above recipe to load, the `campanion` mod has to be loaded, and `proton:bluest_ice` must be a registered item.

Like I mentioned above,
> Inside a `conditions` array, any one of the Json objects inside of it have to "match" in order for the recipe to load (Effective performing an `OR` operation).

Let's see it in practice:
```json5
{
    // ...
    "conditions": [
        {
            "recipeconditions:mod_loaded": "campanion"
        },
        {
            "recipeconditions:item_registered": "proton:bluest_ice"
        }
    ]
}
```
The above recipe will load if the `campanion` mod is loaded, or if the `proton:bluest_ice` item is registered. (They can both be true; this is not an `XOR`).

Now, you may notice, a problem may arise; How can we require both `campanion` *AND* `optifabric` to be loaded? Well, I have a solution for you:
```json5
{
    // ...
    "conditions": [
        {
            "recipeconditions:mod_loaded": ["campanion", "optifabric"]
        }
    ]
}
```
The above recipe will only load if both `campanion` *AND* `optifabric` are loaded mods.

"But how can I require optifabric *not* to be loaded?", you may ask. Here's how:
```json5
{
    // ...
    "conditions": [
        {
            "recipeconditions:mod_loaded": "!optifabric"
        }
    ]
}
```
This works inside arrays as well as single strings.

## Which Conditions are Available to Me?
There is a list of built-in conditions [here](Built-In-Conditions).<br/>
You can also [create your own conditions](Creating-Conditions) using a [Fabric](https://fabricmc.net/) mod.
