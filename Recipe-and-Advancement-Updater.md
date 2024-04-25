# Recipe and Advancement Updater

This Python script updates recipe and advancement files based on food items. It takes a template file containing JSON data for recipes or advancements, a YAML file containing a list of food items, and an output directory to save the updated JSON files.

## Usage

To use the script, run it from the command line with the following arguments:

```
python make_recipe_advancements.py <template> <foods_yaml> <output_dir>
```

- `template`: Path to the template file containing JSON data for recipes or advancements.
- `foods_yaml`: Path to the YAML file containing the list of food items.
- `output_dir`: Directory to save the updated JSON files.

Example:

```
python make_recipe_advancements.py src/main/resources/data/tsm/auto/cooked_food.json src/main/resources/data/minecraft/advancements/recipes/auto/foods.yaml src/main/resources/data/tsm/recipes
```

## YAML Format

The input YAML file should contain a list of food items:

```yaml
foods:
  - bacon
  - ham
  - chicken_leg
  - chicken_wing
  - ground_beef
  - ground_mutton
  - ground_pork
  - liver
  - rib
  - tongue
  - sausage
  - salmon_steak
  - cod_steak
  - tropical_fish_steak
  - pufferfish_steak
  - poison_fish_steak
  - glow_squid_tentacle
  - squid_tentacle
  - bear_steak
  - ground_bear
  - turtle_steak
  - bee_steak
  - camel_steak
  - cat_meat
  - equine_steak
  - llama_steak
```

## Templates

One of two templates are provided: one for advancements or one for recipes.

### Advancements Template

```json
{
  "parent": "minecraft:recipes/root",
  "criteria": {
    "has_<food>": {
      "conditions": {
        "items": [
          {
            "items": [
              "tsm:<food>"
            ]
          }
        ]
      },
      "trigger": "minecraft:inventory_changed"
    },
    "has_the_recipe": {
      "conditions": {
        "recipe": "tsm:cooked_<food><cook>"
      },
      "trigger": "minecraft:recipe_unlocked"
    }
  },
  "requirements": [
    [
      "has_<food>",
      "has_the_recipe"
    ]
  ],
  "rewards": {
    "recipes": [
      "tsm:cooked_<food><cook>"
    ]
  }
}
```

### Recipes Template

```json
{
  "type": "minecraft:<craft>",
  "category": "food",
  "cookingtime": <time>,
  "experience": 0.35,
  "ingredient": {
    "item": "tsm:<food>"
  },
  "result": "tsm:cooked_<food>"
}
```

Replace `<food>`, `<cook>`, and `<time>` with appropriate placeholders.

## Output

The script generates updated JSON files for both recipes and advancements and saves them to the specified output directory.