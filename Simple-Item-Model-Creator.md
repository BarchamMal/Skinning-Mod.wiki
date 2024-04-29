This Python script creates simple generated item models based on a YAML list of item names and saves them to the specified output directory.

## Usage

To use the script, run it from the command line with the following arguments:

```sh
python create_item_models.py <yaml_file> <output_dir>
```

- `yaml_file`: Path to the input YAML file containing a list of item names.
- `output_dir`: Directory to save the generated item models.

Example usage:

```sh
python create_simple_items.py src/main/resources/assets/tsm/models/auto/items.yaml src/main/resources/assets/tsm/models/item
```

## YAML Format

The input YAML file should contain a list of item names:

```yaml
- apple
- wheat_seeds
- stick
- gold_ingot
```

Each item name in the list will be used to generate a corresponding item model.

## Output

The script generates a JSON file for each item model and saves it to the specified output directory.