# Entity Loot Table Creator

This Python script creates JSON loot tables for entities dropping one item (their carcase) based on a YAML file and saves them to the specified output directory.

## Usage

To use the script, run it from the command line with the following arguments:

```
python create_entity_tables.py <yaml_file> <output_dir>

```

- `yaml_file`: Path to the input YAML file containing a list of entities.
- `output_dir`: Directory to save the generated JSON loot tables.

Example usage:

```
python create_entity_tables.py src/main/resources/data/minecraft/loot_tables/auto/mobs.yml src/main/resources/data/minecraft/loot_tables/entities
```

## YAML Format

The input YAML file should follow this format:

```yaml
loot_tables:
  bee:
    - bee
  donkey:
    - donkey
  llama:
    - llama
    - trader_llama
  cat:
    - cat
    - ocelot
  meatless_equine:
    - skeleton_horse
```

Each carcase should be listed with the associated creatures which can drop it.

## Output

The script generates a JSON loot table for each entity carcase and saves it to the specified output directory.
