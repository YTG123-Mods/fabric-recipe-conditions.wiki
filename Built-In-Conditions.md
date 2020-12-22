## Normal Conditions
* `recipeconditions:mod_loaded` (String) - Matches if the passed value is a loaded mod's ID
* `recipeconditions:mod_loaded_advanced` (JsonObject) - Matches if the `id` property of the object is an ID of a loaded mod and the `version` property passes a version comparison successfully with said mod.
    * Example: `{ "id": "manhunt-base", "version": "~1.0" }` will match if `manhunt-base` is loaded and its version is bigger than `1.0` and less than `2.0`.

## Registry Conditions
* `recipeconditions:item_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered item.
* `recipeconditions:block_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered block.
* `recipeconditions:entity_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered entity type.
* `recipeconditions:sound_event_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered sound event.
* `recipeconditions:fluid_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered fluid.
* `recipeconditions:status_effect_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered status effect.
* `recipeconditions:enchantment_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered enchantment.
* `recipeconditions:block_entity_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered BE type.
* `recipeconditions:potion_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered potion.
* `recipeconditions:particle_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered particle type.
* `recipeconditions:painting_motive_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered painting motive.
* `recipeconditions:custom_stat_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered custom stat.
* `recipeconditions:chunk_status_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered chunk status.
* `recipeconditions:rule_test_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered rule test.
* `recipeconditions:pos_rule_test_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered pos rule test.
* `recipeconditions:screen_handler_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered screen handler.
* `recipeconditions:recipe_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered recipe type.
* `recipeconditions:recipe_serializer_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered recipe serializer.
* `recipeconditions:attribute_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered attribute.
* `recipeconditions:stat_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered stat type.
* `recipeconditions:villager_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered villager type.
* `recipeconditions:villager_profession_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered villager profession.
* `recipeconditions:point_of_interest_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered point of interest type.
* `recipeconditions:memory_module_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered memory module type.
* `recipeconditions:sensor_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered sensor type.
* `recipeconditions:schedule_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered schedule.
* `recipeconditions:activity_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered activity.
* `recipeconditions:loot_pool_entry_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered loot pool entry type.
* `recipeconditions:loot_function_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered loot function.
* `recipeconditions:loot_condition_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered loot condition type.
* `recipeconditions:surface_builder_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered surface builder.
* `recipeconditions:carver_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered carver.
* `recipeconditions:feature_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered feature (worldgen).
* `recipeconditions:structure_feature_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered structure feature.
* `recipeconditions:structure_piece_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered structure piece.
* `recipeconditions:decorator_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered decorator.
* `recipeconditions:block_state_provider_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered blockstate provider type.
* `recipeconditions:trunk_placer_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered trunk placer type.
* `recipeconditions:tree_decorator_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered tree decorator type.
* `recipeconditions:feature_size_type_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered feature size type.
* `recipeconditions:biome_source_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered biome source.
* `recipeconditions:chunk_generator_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered chunk generator.
* `recipeconditions:structure_processor_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered structure processor.
* `recipeconditions:structure_pool_element_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered structure pool element.
* `recipeconditions:registry_registered` (String) - Matches if the passed value is a valid `Identifier` of a registered registry (hahayes).
    * I don't think it works on itself (passing `minecraft:root`), but I didn't test it.
