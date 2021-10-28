# More Bundles Config

The More Bundles config allows players or modpack creators to adjust some features and add custom bundles. The config is a json file and is located in `{config_dir}/morebundles/config.json`. It is automatically generated when the mod is first run. To see an example of a config see the default config section.

## Top Level Items
Currently there is only one top level option. It is `dispense_bundled_items` and by default it is true. When enabled, if a dispenser tries to dispense a bundle which contains items, it will instead dispense an item from that bundle.

## Modifying Regular Bundle
The `regular_bundle` option should be a dictionary with at most two keys, `capacity` and `large_capacity`. The first describes the default capacity of the vanilla bundle and the latter is the capacity of the built-in large bundle.

Here is an example taken from the default config:
```json
"regular_bundle": {
  "capacity": 64,
  "large_capacity": 256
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