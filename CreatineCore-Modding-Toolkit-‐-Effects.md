## CONTROL FLOW STATEMENTS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `IF;ELSE_IF;ELSE` | `IF = { limit = { condition_1 } effect_1 } ELSE_IF = { limit = { condition_2 } effect_2 } ELSE = { effect_3 }` | IF statements allow to execute commands only if certain conditions are met | It serves as an equivalent of `any_owned = { limit = { owner = ... } owner = { ... }`. Each subsequent block does not require all three to be present. For example: `IF = { limit = { tag = PRU } any_pop = { militancy = 1 } } ELSE_IF = { limit = { tag = FRA } any_pop = { militancy = 2 } } ELSE = { militancy = 3 }` means if country is Prussia any POP will receive 1 militancy, if it's not Prussia but France all POPs will receive 2 militancy and if it's not Prussia and not France any country that see this effect will gain 3 militancy to its POPs. You can use blocks in different ways like `IF = {} ELSE = {}` or `IF = {} ELSE_IF = {}` without `ELSE` |

## CONDITIONS
| Name | Syntax | Condition | Scope | Comment |
|---|---|---|---|---|
| `country_religion` | `country_religion = religion_name` | Checks whether a country has the specified state religion. | Country | Checks whether a country has a state religion from the list in `religion.txt` in the /common folder. |
| `has_province_flag` | `has_province_flag = flag_name` | Checks for the presence of the specified province flag. | Province | Restores the functionality of the province flags originally intended in vanilla. The syntax works the same as `country_flag` and `global_flag`, only at the province level. |
| `unit_enabled` | `unit_enabled = unit_name` | Checks whether a unit is available for production by a country. | Country | Depends on unlocking the unit for production through technologies, inventions, decisions, and events. Names are taken from the unit filenames in the /units folder. |

## EVENT\DECISION EFFECTS 

| Name | Syntax | Effect | Scope | Comment |
|---|---|---|---|---|
| `activate_invention` | `activate_invention = invention_name` | Activates the specified invention. | Country | Works the same way as the vanilla `activate_invention` console command. |
| `activate_unit` | `activate_unit = unit_name` | Enables production of the unit for a country. | Country | Works as vanilla `activate_unit` tech effect. Also can be used as a console command. |
| `assimilate` | `assimilate = { culture = culture_name religion = religion_name amount = % }` | Converts the specified percentage of POPs to the specified culture and (or) religion | POP | The vanilla `assimilate` effect works the same without the block. Can be used with just culture or just religion, as well as both together within the same block. Decimals are used to indicate the percentage. |
| `clr_province_flag` | `clr_province_flag = flag_name` | Removes a previously set flag from a province. | Province | Restores the functionality of the province flags originally intended in vanilla. The syntax works the same as `country_flag` and `global_flag`, only at the province level. |
| `create_substate` | `create_substate = TAG` | Turns a country into a substate of state in scope. | Country | Works the same as vanilla create_vassal, except it creates a substate. Also can be used as a console command. |
| `deactivate_invention` | `deactivate_invention = invention_name` | Makes a previously discovered invention unavailable. | Country | Also revokes the effects of the researched invention. The invention becomes available to be discovered again. To prevent rediscovery, restrict re-researching if necessary by adding conditions to the invention's limit = {} block. Also can be used as a console command. |
| `deactivate_unit` | `deactivate_unit = unit_name` | Blocks further production of the unit for a country. | Country | Restores the functionality of an effect that existed in vanilla. Also can be used in technology\invention effect or as a console command. |
| `join_war` | `join_war = { side = { condition1 } against = { condition2 } leader = yes\no }` | Makes a country a participant in an ongoing war(s). | Country | The `side = {}` block specifies the country or countries on whose side the country will join the war. The `against = {}` block specifies the country or countries against which the country will join the war. Both blocks can be used together or separately, allowing the player to specify the required range of military conflicts to participate in. `leader = yes\no` determines whether the country joining the war will become the war(s) leader or not. |
| `move_pop` | `move_pop = { where = province_id amount = % }` | Moves part (or all) of the specified POP (or POPs) to the specified province. | POP | Decimals are used to indicate the percentage. Also fixes the behavior of the original move_pop (POPs are no longer absorbed by an existing POP in the province when religion and type match). |
| `set_province_flag` | `set_province_flag = flag_name` | Sets a specific flag for a province. | Province | Restores the functionality of the province flags originally intended in vanilla. The syntax works the same as `country_flag` and `global_flag`, only at the province level. |

## EVENT\DECISION MODIFIERS

| Name | Syntax | Effect | Scope | Comment |
|---|---|---|---|---|
| `accepted_pop_consciousness_modifier` | `accepted_pop_consciousness_modifier = n` | Increases the monthly consciousness gain of accepted culture(s) POPs nationwide. | Country | There was no analog in vanilla. |
| `accepted_pop_militancy_modifier` | `accepted_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of accepted culture(s) POPs nationwide. | Country | There was no analog in vanilla. |
| `colonial_pop_consciousness_modifier` | `colonial_pop_consciousness_modifier = n` | Increases\Decreases the monthly consciousness gain of all POPs in colonial provinces. | Country | An effect opposite to `core_pop_consciousness_modifier`, where consciousness changed for all POPs in non-colonial provinces. |
| `colonial_pop_militancy_modifier` | `colonial_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of all POPs in colonial provinces. | Country | An effect opposite to `core_pop_militancy_modifier`, where militancy changed for all POPs in non-colonial provinces. |
| `pop_income_modifier` | `pop_income_modifier = %` | Increases\Decreases POPs' after-tax income by a percentage nationwide. | Country | Every income a POP receives is increased by this many percent after the income tax is taken, so the POPs keep the extra money to spend. The extra money is created out of nothing. Decimals are used to indicate the percentage between 1% to 100%). The formula that calculates the base percentage is located in `defines_ccore.txt` in the /common folder. Change the RGO_INPUT_TECH localization key for the effect description. Also works for technology and invention effects. |
| `primary_pop_consciousness_modifier` | `primary_pop_consciousness_modifier = n` | Increases\Decreases the monthly consciousness gain of primary culture POPs nationwide. | Country | There was no analog in vanilla. |
| `primary_pop_militancy_modifier` | `primary_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of primary culture POPs nationwide. | Country | There was no analog in vanilla. |
| `prov_accepted_con_modifier` | `prov_accepted_con_modifier = n` | Increases\Decreases the monthly consciousness gain of accepted culture(s) POPs in province. | Province | There was no analog in vanilla. |
| `prov_accepted_mil_modifier` | `prov_accepted_mil_modifier = n` | Increases\Decreases the monthly militancy gain of accepted culture(s) POPs in province. | Province | There was no analog in vanilla. |
| `prov_non_accepted_con_modifier` | `prov_non_accepted_con_modifier = n` | Increases\Decreases the monthly consciousness gain of non-accepted POPs in province. | Province | Works like `non_accepted_pop_consciousness_modifier` but on a province level. |
| `prov_non_accepted_mil_modifier` | `prov_non_accepted_mil_modifier = n` | Increases\Decreases the monthly militancy gain of non-accepted POPs in province. | Province | Works like `non_accepted_pop_militancy_modifier` but on a province level. |
| `prov_primary_con_modifier` | `prov_primary_con_modifier = n` | Increases\Decreases the monthly consciousness gain of primary culture POPs in province. | Province | There was no analog in vanilla. |
| `prov_primary_mil_modifier` | `prov_primary_mil_modifier = n` | Increases\Decreases the monthly militancy gain of primary culture POPs in province. | Province | There was no analog in vanilla. |

## TECH/INVETION EFFECTS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `accepted_pop_consciousness_modifier` | `accepted_pop_consciousness_modifier = n` | Increases the monthly consciousness gain of accepted culture(s) POPs nationwide. | There was no analog in vanilla. |
| `accepted_pop_militancy_modifier` | `accepted_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of accepted culture(s) POPs nationwide. | There was no analog in vanilla. |
| `colonial_pop_consciousness_modifier` | `colonial_pop_consciousness_modifier = n` | Increases\Decreases the monthly consciousness gain of all POPs in colonial provinces. | An effect opposite to `core_pop_consciousness_modifier`, where consciousness changed for all POPs in non-colonial provinces. |
| `colonial_pop_militancy_modifier` | `colonial_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of all POPs in colonial provinces. | An effect opposite to `core_pop_militancy_modifier`, where militancy changed for all POPs in non-colonial provinces. |
| `deactivate_unit` | `deactivate_unit = unit_name` | Blocks further production of the unit for a country. | Restores the functionality of an effect that existed in vanilla. Also can be used in event\decision effect or as a console command. |
| `factory_maintenance` | `factory_maintenance = %` | Increases\Decreases the daily factory maintenance cost percentage nationwide. | Works the same as the vanilla `factory_maintenance` modifier, simply made available for use in technologies and inventions. |
| `pop_income_modifier` | `pop_income_modifier = %` | Increases\Decreases POPs' after-tax income by a percentage nationwide. | Every income a POP receives is increased by this many percent after the income tax is taken, so the POPs keep the extra money to spend. The extra money is created out of nothing. Decimals are used to indicate the percentage between 1% to 100%). The formula that calculates the base percentage is located in `defines_ccore.txt` in the /common folder. Change the RGO_INPUT_TECH localization key for the effect description. Also works for events and decisions effects. |
| `primary_pop_consciousness_modifier` | `primary_pop_consciousness_modifier = n` | Increases\Decreases the monthly consciousness gain of primary culture POPs nationwide. | There was no analog in vanilla. |
| `primary_pop_militancy_modifier` | `primary_pop_militancy_modifier = n` | Increases\Decreases the monthly militancy gain of primary culture POPs nationwide. | There was no analog in vanilla. |

## POLITICAL (REFORM) EFFECTS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `pop_build_infrastructure` | `pop_build_infrastructure = yes\no` | Allows or prohibits capitalists from building structures other than factories. | Used inside a `rules = {}` block in `issues.txt` in the /common folder. Before this separation, the vanilla `pop_build_factory` setting determined whether capitalists could build both factories and railroads. There is now a separate setting for factories and a separate setting for infrastructure. Without the new rule in your issues, capitalists will not build railways/infrastructure, so add `pop_build_infrastructure` rule to your economic policies/reforms before enabling. |

## OTHER

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `accepted_culture_only` | `accepted_culture_only = yes` | Restricts unit recruitment exclusively to accepted culture(s) POPs. | Place this line below the `unit_type` line in any land unit's file in /units. Compatible with other restrictions. |
| `colonial_only` | `colonial_only = yes` | Restricts unit recruitment exclusively to colonial states. | Place this line below the `unit_type` line in any land unit's file in /units. Compatible with other restrictions. |
| `goods_consumption` | `goods_consumption = { good_1 = amount good_2 = amount }` | Used to assign daily maintenance to in-game buildings (such as forts and railroads) using resources and their purchase. | Set this block after goods_cost={}. Up to 16 goods per building are enabled. Only buildings with `province = yes` are supported (forts, railroads, naval bases). Add an `instantTextBoxType` block with name `naval_base_expense` to country_budget.gui (for example copy `debt_val` `instantTextBoxType` block, rename it and set position somewhere else on the screen) to see amount of money you spend to purchase goods for building maintenance. A tooltip detailing the specific goods and total costs will appear when hovering over the number. |
| `non_accepted_only` | `non_accepted_only = yes` | Restricts unit recruitment exclusively to non-accepted culture(s) POPs. | Place this line below the `unit_type` line in any land unit's file in /units. Compatible with other restrictions. |
| `non_colonial_only` | `non_colonial_only = yes` | Restricts unit recruitment exclusively to non-colonial states. | Place this line below the `unit_type` line in any land unit's file in /units. Compatible with other restrictions. |
| `primary_culture_only` | `primary_culture_only = yes` | Restricts unit recruitment exclusively to primary culture POPs. | Place this line below the `unit_type` line in any land unit's file in /units. Compatible with other restrictions. |
| superevent sounds | `picture_name = "sound_file.wav"` | Allows triggering a specified `.wav` file when an event fires, pausing other music. | The sound is tied to a specific event picture. Add a line following the syntax example to the `music.txt` file in the `z_CreatineCore\watch` folder. The picture name is entered without an extension, while the sound file name must include `.wav`. Only `.wav` files are supported (standard PCM). A renamed mp3 will not work. |

## CONSOLE COMMANDS

| Name | Syntax | Effect | Comment |
|---|---|---|---|
| `activate_unit` | `activate_unit unit_name` | Enables production of the unit for a country. | Works as vanilla `activate_unit` tech effect. Also can be used in event\decision effects. |
| `change_color` | `change_color TAG R G B` | Sets the country's color on the political map. | `TAG` defines country, `R G B` are for RGB coordinates (0-255 for every number) |
| `create_substate` | `create_substate TAG1 TAG2` | Turns a specified country into a substate. | `TAG1` will become an overlord and `TAG2` will become its substate. Also can be used as a event\decision effects. |
| `deactivate_invention` | `deactivate_invention = invention_name` | Makes a previously discovered invention unavailable. | Also revokes the effects of the researched invention. The invention becomes available to be discovered again. To prevent rediscovery, restrict re-researching if necessary by adding conditions to the invention's limit = {} block. Also can be used in event\decision effects. |
| `deactivate_unit` | `deactivate_unit unit_name` | Blocks further production of the unit for a country. | Restores the functionality of an effect that existed in vanilla. Also can be used in event\decision\technology\invention effects. |