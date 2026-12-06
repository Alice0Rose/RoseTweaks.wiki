# Features
This mod buffs all of the precursors (except the Cybrex because they obviously don't need any buffs) to make them all roughly equal in value. The goal of this mod is to make hunting down your precursor's artifacts and finishing their quest an important part of every playthrough, not just the ones you get lucky enough to roll the Cybrex :P To ensure you can take advantage of the buffed home systems of the precursors, they also spawn much closer to your capital system.

Additionally, this mod gives Nomadic empires +5 Max Districts to all their arkships once they finish a precursor to make up for them not being able to use the precursor planets ^^

The changes to the precursors are as follows:
- Vultaum:
	- Homeworld changed to a tomb world and increased to size 30
	- Vultaum Reality Computer gives +0.5 Society to Biologists and Engineering to Engineers
	- Relic now gives -15% pop amenities usage and +5 stability

- Yuht:
	- Homeworld changed to a tomb world and increased to size 35
	- Relic now gives the -25% ship upkeep permanently and when activated gives +1 planet build queue

- First League:
	- Homeworld increased to size 30 and given a decision for Hive and Machine empires to convert it to a Hive/Machine world
	- First League Filing Building bonus increased from +0.25 to +1 unity

- Irassian:
	- Homeworld changed to a tomb world and increased to size 35
	- Relic now gives +20 years and +20% leader lifespan

- Zroni:
	- Homeworld given a tomb world moon of size 30
	- Relic now gives +25% damage against psionic empires and +15% monthly unity and +5% society research to non-psionic empires

- Baol:
	- Homeworld increased to size 35
	- Relic now gives +15% pop growth and mechanical assembly (or +25% society research for Wilderness empires)
	- Completing the Secrets of the Baol special project now gives Terrestrial Sculpting and Ecological Adaptation techs and gives Climate Restoration as a guaranteed research option

- adAkkaria:
	- Final event choice between freeing and keeping the souls now changes the homeworld to a size 30 gaia world if you free the souls or changes the homeworld to a tomb world of size 20 if you don't

- Inetians:
	- Precursor system now has 3 habitable worlds, each size 23
	- Relic now gives -50% orbital bombardment damage and gives +25% monthly trade and -50% ship logistic upkeep

# Compatibility
This mod overrides a collection of files related to the precursors and their relics, but it should generally be compatible with other mods so long as they don't also override things related to the precursors. This mod has built-in compatibility with "Guilli's Planet Modifiers and Features" :)

common\buildings\05_research_buildings.txt
- building_vultaum_reality_computer

common\relics\relics.txt
- r_zro_crystal
- r_the_last_baol
- r_reality_perforator
- r_pox_sample
- r_cryo_core
- r_weather_manipulator

common\solar_system_initializers\ancient_relics_initializers.txt
- Zrocursor_system
- relic_system_4 (unmodified, but must be overridden due to v4.6 bug)
- last_baol_system
- mechanocalibrator_system (unmodified, but must be overridden due to v4.6 bug)
- rubricator_system (unmodified, but must be overridden due to v4.6 bug)

common\solar_system_initializers\cosmic_storm_initializers.txt
- weathermanipulators_home_system
- adSalivul_system
- adSul_system

common\solar_system_initializers\prescripted_species_systems.txt
- vultaumar_system
- yuhtaan_system
- fen_habbanis_system
- irass_system
- cybrex_system (unmodified, but must be overridden due to v4.6 bug)
- ai_titawin_init (unmodified, but must be overridden due to v4.6 bug)

common\special_projects\03_projects_cosmic_storms.txt
- INETIAN_PROJECTS_01

common\static_modifiers\10_static_modifiers_ancient_relics.txt
- yuht_cryo_core

events\ancient_relics_arcsite_events_1.txt
- ancrel.14
- ancrel.2014

events\ancient_relics_arcsite_events_2.txt
- ancrel.10300

events\precursor_events.txt
- precursor.98
- precursor.598
- precursor.1098
- precursor.1598
- precursor.2098

events\precursor_events_cosmic_storms.txt
- cstorms.2230
- cstorms.2350
- cstorms.2355