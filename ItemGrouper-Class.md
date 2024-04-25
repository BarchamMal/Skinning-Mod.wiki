The `ItemGrouper` class is responsible for grouping items or blocks into specified item groups within The Skinning Mod. It provides methods for adding items or blocks to item groups, allowing for the organization and categorization of items in the game.

### Methods

#### `GroupItem(Item item, ItemGrouped[] groups)`

This method groups an `Item` object into one or more specified item groups.

- **Parameters**:
  - `item`: The `Item` object to be grouped.
  - `groups`: An array of `ItemGrouped` objects representing the target item groups where the item should be added.

#### `GroupItem(Block item, ItemGrouped[] groups)`

This method groups a `Block` object into one or more specified item groups.

- **Parameters**:
  - `item`: The `Block` object to be grouped.
  - `groups`: An array of `ItemGrouped` objects representing the target item groups where the block should be added.

### Examples

#### Example 1:

```java
ItemGrouper.GroupItem(EQUINE_STEAK, new ItemGrouped[]{new ItemGrouped(ItemGroups.FOOD_AND_DRINK, COOKED_CAT_STEAK)});
ItemGrouper.GroupItem(COOKED_EQUINE_STEAK, new ItemGrouped[]{new ItemGrouped(ItemGroups.FOOD_AND_DRINK, EQUINE_STEAK)});
ItemGrouper.GroupItem(LLAMA_STEAK, new ItemGrouped[]{new ItemGrouped(ItemGroups.FOOD_AND_DRINK, COOKED_EQUINE_STEAK)});
ItemGrouper.GroupItem(COOKED_LLAMA_STEAK, new ItemGrouped[]{new ItemGrouped(ItemGroups.FOOD_AND_DRINK, LLAMA_STEAK)});
```

In this example, various types of steaks (e.g., `EQUINE_STEAK`, `COOKED_EQUINE_STEAK`, etc.) are grouped into the `FOOD_AND_DRINK` item group.

#### Example 2:

```java
ItemGrouper.GroupItem(LLAMA_CARCASE, new ItemGrouped[]{new ItemGrouped(CARCASES_GROUP, MEATLESS_CAMEL_CARCASE)});
ItemGrouper.GroupItem(SKINLESS_LLAMA_CARCASE, new ItemGrouped[]{new ItemGrouped(CARCASES_GROUP, LLAMA_CARCASE)});
ItemGrouper.GroupItem(MEATLESS_LLAMA_CARCASE, new ItemGrouped[]{new ItemGrouped(CARCASES_GROUP, SKINLESS_LLAMA_CARCASE)});
```

In this example, various types of carcasses (e.g., `LLAMA_CARCASE`, `SKINLESS_LLAMA_CARCASE`, etc.) are grouped into the `CARCASES_GROUP` item group.

These examples demonstrate how the `ItemGrouper` class is used to organize items or blocks within specific item groups, facilitating a structured and cohesive gameplay experience within The Skinning Mod.