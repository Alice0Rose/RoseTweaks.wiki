# Features
This mod adds a set of edicts that, when activated, remove their corresponding repeatable technologies from the pool of technologies that can be drawn. This allows you to enable tech automation in the late game without wasting the majority of your science production on technologies that are useless to you!

Note that there will always be a one tech delay between activation or deactivation of the edicts and their corresponding techs disappearing/reappearing, as the edicts only affect what techs are drawn after a tech has been completed.

The edicts will also only show up once you have the ability to research the technologies they would remove, as to not clog the edict menu in the early game ^-^

# Compatibility
Because of the way this mod works, it has to override all technologies that the edicts affect, which are as follows:

#### common\technology\00_eng_tech_repeatable.txt
- tech_repeatable_improved_tile_mineral_output
- tech_repeatable_improved_military_station_damage
- tech_repeatable_improved_military_station_health
- tech_repeatable_improved_armor_output
- tech_repeatable_weapon_type_explosive_damage
- tech_repeatable_weapon_type_explosive_fire_rate
- tech_repeatable_weapon_type_kinetic_damage
- tech_repeatable_weapon_type_kinetic_fire_rate

#### common\technology\00_machine_age_tech_repeatable.txt
- tech_cosmogenesis_crisis_4
- tech_cosmogenesis_crisis_5
- tech_cosmogenesis_thesis

#### common\technology\00_phys_tech_repeatable.txt
- tech_repeatable_improved_tile_energy_output
- tech_repeatable_improved_shield_output
- tech_repeatable_weapon_type_energy_damage
- tech_repeatable_weapon_type_energy_fire_rate

#### common\technology\00_soc_tech_repeatable.txt
- tech_repeatable_improved_tile_food_output
- tech_repeatable_improved_core_system_cap
- tech_repeatable_improved_army_damage
- tech_repeatable_improved_army_health
- tech_repeatable_improved_leader_life_span
- tech_repeatable_weapon_type_strike_craft_fire_damage
- tech_repeatable_weapon_type_strike_craft_fire_rate

To work with other mods that modify these technologies or add their own repeatable technologies, a patch mod is required. Below are some I have already created for my own mods and mods I regularly play with, which can be used as a template for creating your own patch mods :)

[Better Tech Automation (Rose Tweaks Patch)](https://steamcommunity.com/sharedfiles/filedetails/?id=3394682430)

[Better Tech Automation (Gigastructural Engineering Patch)](https://steamcommunity.com/sharedfiles/filedetails/?id=3394682592)