# More Bundles Config

## DISCLAIMER: A LOT OF THIS INFORMATION IS OUTDATED AS OF VERSION 0.3.0 AND WILL BE UPDATED SOON

The More Bundles config allows players or modpack creators to adjust some features and add custom bundles. The config is a json file and is located in `{config_dir}/morebundles/config.json`. It is automatically generated when the mod is first run. To see an example of a config see the default config section.

## Top Level Items
There are two top-level options.

### fail_policy
This option determines what the mod will do when there are mistakes in the config. (Mistakes may occur when loading configs from older versions). It can only be one of these:
* IGNORE - This is not recommended. This makes it so that no warnings/non-fatal errors are outputted.
* WARN - This will output warnings/non-fatal error.
* FAIL ON ERROR - Will crash the game if any non-fatal errors are encountered.
* FAIL ON WARNING - Will crash the game if any warnings or non-fatal errors are encountered.

### dispense_bundled_items
When true, if a dispenser tries to dispense a bundle with items inside of it, it will instead dispense an item from the bundle.

## Modifying Builtin Bundles
The `builtin_bundles` option should be a dictionary with three keys: `regular`, `large` and `bread_bowl`. Each of these entries should have two entries `enabled` and `capacity`. The regular bundle cannot be disabled and as such, its `enabled` entry can be omitted.

Note: This was changed recently. Fore more information see [here](https://github.com/BelgianSalamander/MoreBundles/wiki/Config-Changes#013)

Here is an example taken from the default config:
```json
"builtin_bundles": {
  "regular": {
    "capacity": 128
  },
  "large": {
    "enabled": false,
    "capacity": 256
  },
  "bread_bowl": {
    "enabled": false,
    "capacity": 32
  }
}
```

## Custom Bundles
The `bundles` key should point to a list of Json object which each represent a custom bundle. Here are the keys available.
* `id`: The id of the bundle. This is required. An example of an id is `"iron_bundle"`
* `create_normal`: Whether or not the normal version of this bundle should be generated. The namespaced id of this item will be `morebundles:{id}`. By default this is true
* `create_large`: Whether or not the large version of this bundle should be generated. The namespaced id of this item will be `morebundles:large_{id}`. By default this is true
* `capacity`: The default capacity of the bundle. This is required only if `create_normal` is true
* `large_capacity`: The default capacity of the large version of this bundle. This is only required if `create_large` is true
* `generate_models` Whether the mod should automatically generate models for these items. By default this is false

### Textures
A `textures` dictionary can also be specified. This tells the mod to automatically generate textures for these items. The only two entries should be `regular` and `large`. This dictionary should contain a `type` element which specifies the type of texture generator to use. The only available type as of now is `"material"` and takes as an argument a `material` key which tells the texture generator what material it should try to imitate.

(Currently the material key can only take in a Minecraft texture. This will be fixed.)

Here is an example from the iron bundle:
```json
"textures": {
 "regular": {
  "type": "material",
  "material": "minecraft:iron_ingot"
 },
 "large": {
  "type": "material",
  "material": "minecraft:iron_ingot"
 }
}
```

The above will generate four textures:
* morebundles:item/iron_bundle
* morebundles:item/iron_bundle_filled
* morebundles:item/large_iron_bundle
* morebundles:item/large_iron_bundle_filled

# Resources, recipes, models, textures and names
The config has some limited options to automatically generate textures and models but these can also be manually specified. This method is also the way to specify recipes and names.

To specify these place these resources in the `{config_dir}/morebundles/resources/` directory. This should be structured just like a resource pack apart from the fact that the pack.mcmeta file is not needed. The default config defines names, textures, models and recipes and it is recommended you take a look at it.

# Default Config
When the mod runs, if the config directory is missing it will automatically generate the default config. This contains a `config.json` file and also a bunch of resources. It adds nine items.
* Iron Bundle
* Large Iron Bundle
* Gold Bundle
* Large Gold Bundle
* Diamond Bundle
* Large Diamond Bundle
* Netherite Bundle
* Large Netherite Bundle
* Santa's Bag (A bundle with essentially infinite capacity)

***
This page was edited on 28/10/2021