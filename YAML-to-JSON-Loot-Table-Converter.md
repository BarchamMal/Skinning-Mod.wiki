This Python script is named `loot_table_generator.py` and converts YAML loot table data to JSON loot tables. It's designed to handle various loot table pools, which are used throughout this mod.

## Usage

To use the script, run it from the command line with the following arguments:

```sh
python yaml_to_json.py <yaml_file> <output_dir>
```

- `yaml_file`: Path to the input YAML file containing loot table data.
- `output_dir`: Directory to save the generated JSON loot tables.

Example usage:

```sh
python loot_table_generater.py src/main/resources/data/tsm/loot_tables/auto/loot_tables.yaml src/main/resources/data/tsm/loot_tables/carcases
```

## Supported Formats

The script supports the following loot table formats:

- **Single Item Quantity**: Specifies a single item with a fixed quantity.
- **Min-Max Quantity Range**: Specifies a range of quantities for an item.
- **Rare Drops with Very Low Chance**: Specifies a rare drop with a very low chance of occurring.
- **MultiItem Type**: Specifies multiple items of different types with a fixed count.

## Script Structure

The script consists of the following main components:

1. **Delete Function**: A function to delete files.
2. **Pool Creation Functions**: Functions to create JSON pool structures for different loot table formats.
3. **Main Function**: The main function that converts YAML loot tables to JSON format.

## Examples

Below are examples of the supported loot table formats:

- **Single Item Quantity**:
  
  ```yaml
  skeleton_carcase:
    minecraft:arrow: 5
  ```
  This type would contain 5 arrows. No multiple rolls, just a pool with a min max of 5 and 5.

- **Min-Max Quantity Range**:

  ```yaml
  zombie_carcase:
    minecraft:rotten_flesh: [2, 5]
  ```
  This type would be a pool with, still one item, but with a min of 2 and a max of 5

- **Rare Drops with Very Low Chance**:

  ```yaml
  rare_skeleton_carcase:
    minecraft:bone: "minecraft:arrow"
  ```
  Here the bone would be the rare item, there would be a 1 in 50 chance that an bone would drop and a 49 in 50 chance that an arrow would drop.

- **MultiItem Type**:

  ```yaml
  woolly_hide:
    multi_wool:
      count: 8
      types:
        - 'minecraft:white_wool'
        - 'minecraft:black_wool'
        - 'minecraft:brown_wool'
        - 'minecraft:gray_wool'
  ```
  Here there would be equal chances that any of these items would drop, and the min-max would be 8.

```yaml
example_item:
  multi_veggie:
    count: 1
    types:
      - 'minecraft:carrot'
      - 'minecraft:potato'
      - 'minecraft:beetroot'
      - 'minecraft:pumpkin'
  minecraft:gold_ingot: "minecraft:rotten_flesh"
  minecraft:rotten_flesh: [0, 8]
  minecraft:iron_nugget: 3
```
Heres an example with all of them