### Overview
The `Meats.java` file contains definitions for *all* the meats in The Skinning Mod and also various food components used in The Skinning Mod. These components serve as the basis for all the of meats added my mod.

### Food Components
- **GROUND_MEAT_FOOD**: Used for primary meats such as steaks or ground meats. Cooked variant: `HAMBURGER_FOOD`
- **SAUSAGE_FOOD**: Utilized for sausages and other small food items like bacon. Cooked variant: `SAUSAGE_FOOD`
- **RARE_MEAT_FOOD**: Designated for uncommon meats like ribs, liver, or tongue. If raw, these meats provide less hunger and saturation compared to normal foods, but when cooked, they offer higher nourishment. Cooked variant: `COOKED_RARE_MEAT_FOOD`
- **POISON_MEAT_FOOD**: Shares the same attributes as `RARE_MEAT_FOOD`, but with a 90% chance of inflicting the poison effect for 5 seconds when raw, and a 40% chance when cooked. Cooked Variant: `COOKED_TOXIC_MEAT_FOOD`

### Notes
- The food components are defined in no particular order, but each cooked variant must be defined, registered, and grouped immediately after its raw counterpart.
- To maintain code cleanliness, all food items within the file utilize the `createFood()` method.

The `createFood()` method:
```java
private static Item createFood(FoodComponent foodComponent) {
    return new Item(new FabricItemSettings().food(foodComponent));
}
```

### Example Usage
To demonstrate the usage of these food components, consider the following code snippet:

```java
// Defining a rare meat food item
public static final Item LIVER = createFood(RARE_MEAT_FOOD);

// Defining a cooked rare meat food item
public static final Item COOKED_RIB = createFood(COOKED_RARE_MEAT_FOOD);
```

This snippet illustrates the creation of a rare meat food item and its cooked variant, utilizing the `createFood()` method defined within the `Meats.java` file.