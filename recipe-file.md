# The recipe file
The recipe file consists of two major parts **items** and **recipes**

## Items
The item list is defined as a list of lists, containing strings (referred to as item declaration).
The contents of each item declaration describe an item eligible for crafting.

A typical item declaration looks like this:

```clojure
  [:mc_planks "minecraft:planks:Oak Wood Planks" "minecraft:planks:Birch Wood Planks"]
```

The first item of the item declaration is a short string that eases referring to a specific item (referred to as shortid).

shortid collisions should be avoided.

The tail of the list contains strings consisting of the OpenComputers item name and OpenComputers item label, combined as `(.. name ":" label)` or `name..":"..label` (referred to as referid).

## Recipe
TODO