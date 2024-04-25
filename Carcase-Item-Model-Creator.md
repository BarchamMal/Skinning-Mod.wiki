This Python script creates carcase item models based on a YAML dictionary and saves them to the specified output directory.

## Usage

To use the script, run it from the command line with the following arguments:

```sh
python create_carcases.py <yaml_file> <output_dir>
```

- `yaml_file`: Path to the input YAML file containing dictionaries of item names and categories.
- `output_dir`: Directory to save the generated carcase item models.

Example usage:

```sh
python create_carcases.py src/main/resources/assets/tsm/models/auto/carcases.yaml src/main/resources/assets/tsm/models/item
```

## YAML Format

The input YAML file should follow this format:

```yaml
t_b_c:
  bee_exoskeleton:
    category: bee
  shelled_bee_carcase:
    category: bee
  bee_carcase:
    category: bee
t_h_c:
  meatless_equine_carcase:
    category: equine
  skinless_equine_carcase:
    category: equine
  horse_carcase:
    category: equine
  donkey_carcase:
    category: equine
  mule_carcase:
    category: equine
```

Each template carcase name contains a dictionary of item names and their associated categories. The `catagory` represents the folder in which the texture for the item is stored

## Output

The script generates a JSON file for each carcase item model and saves it to the specified output directory.