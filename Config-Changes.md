Because this mod is still in beta, the format of the config is subject to change. This page lists all changes ever made.

# 0.1.3
0.1.3 made two changes to the config

Firstly, it removed the `regular_bundle` key and replaced it with the `builtin_bundles` key. This new entry should contain three other entries `regular`, `large` and `bread_bowl` which each correspond to a builtin item. Each of these entries contain two entries: `enabled` and `capacity`. The regular bundle cannot be disabled and as such its `enabled` entry can be omitted.

It also added a new top level entry called `fail_policy`. This can be one of these:
* IGNORE - This is not recommended. This makes it so that no warnings/non-fatal errors are outputted.
* WARN - This will output warnings/non-fatal error.
* FAIL ON ERROR - Will crash the game if any non-fatal errors are encountered.
* FAIL ON WARNING - Will crash the game if any warnings or non-fatal errors are encountered.

Note: Configs that worked in versions 0.1.0 - 0.1.2 will still work in versions 0.1.3 and up. However - in the future, the support will be dropped and not including these changes in the config will cause the game to crash upon load. To get a new config, either edit it manually, or you can delete the `config/morebundles/` folder and run a recent version of the mod to regenerate the default config.