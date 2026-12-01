# Features
This mod reworks cosmic storms to be less impactful and significantly less punishing if you choose not to interact with them. This is done by removing devastation from all storms except Nexus storms, making Planetary Shields more effective at reducing the negatives of storms, reducing and changing the modifiers for all storms, and making Nexus storms unable to spawn naturally and restricted to specific events like the Storm Chasers final situation or the adAkkaria super evil relic.

Additionally, all Galactic Community resolutions related to Cosmic Storms are removed by this mod because they tend to clog up the the resolution queue and don't really do anything aside from giving some of the techs. Speaking of techs, this mod makes the Storm Manipulation tech able to show up even if you haven't encountered enough storms, preventing you from getting locked out of the ascension perk due to bad luck :)

A detailed breakdown of all storm effects (with reduced negatives from Planetary Shields shown in parentheses) follows:
- Electrical Storm
	- Planets:
		- +5% Resources from Jobs
		- +15% (+5%) job upkeep 
	- Ships:
		- +25% Sublight speed
	- Aftermath:
		- +2.5%/5%/7.5% Energy from jobs
		- -5%/10%/15% Planetary build speed

- Particle Storm
	- Planets:
		- +0.1 Volatile motes from Farmers, Miners, and Technicians
		- +15% (+5%) job upkeep 
	- Ships:
		- +0.25 Unity per ship in the storm
		- +15% (+5%) Ship upkeep
	- Aftermath:
		- +0.02/0.04/0.06 Volatile motes per pop
		- -1.5%/3%/4.5% Mechanical pop assembly speed
		- -5%/10%%/15% Minerals from jobs

- Gravity Storm
	- Planets:
		- +25% Enforcer Output
		- +25% Entertainer Output
		- +25% Administrator Output
		- +0.25 (+0.1) Consumer Goods for Individualistic or Energy for Gestalt upkeep for Farmers, Miners, and Technicians
		- +15% (+5%) job upkeep 
	- Ships:
		- +5% Sublight speed per ship size
		- -2.5% (0%) Ship weapons damage per ship size
	- Aftermath:
		- +5%/10%/15% Unity from jobs
		- +10%/20%/30% Building and district cost

- Magnetic Storm
	- Planets:
		- -75% Metallurgist Upkeep
		- +50% (+10%) Station upkeep
		- -25% (-10%) Planetary build speed
		- +15% (+5%) job upkeep
	- Ships:
		- -15% Ship upkeep
		- -15% (-5%) Ship build speed
	- Aftermath:
		- -5%/7.5%/10% Metallurgist Upkeep
		- -2.5%/5%/7.5% Planetary build speed	
		
- Radiant Storm
	- Planets:
		- +75% Mining station output
		- +125% Research station output
		- +15% (+5%) job upkeep
	- Ships:
		- Disables cloaking
	- Aftermath:
		- +25%/50%/75% Defense army damage
		- −1.5%/3%/4.5% Pop growth speed
		- +2.5%/5%/7.5% Pop amenities usage
	
- Stardust Storm
	- Planets:
		- +25% Strategic resource gatherer output
		- +25% Farmer output
		- +25% Miner output
		- +25% Technician output
		- +15% (+5%) Enforcer upkeep
		- +15% (+5%) Entertainer upkeep
		- +15% (+5%) Administrator upkeep
		- Lowers Intel
		- +15% (+5%) job upkeep
	- Ships:
		- Can cross closed borders
		- -15% (-5%) Sublight speed
		- +10 Cloaking strength
	- Aftermath:
		- +0.02/0.04/0.06 Rare crystals per pop
		- +5%/10%/15% Crime
		- −2.5%/5%/7.5% Food from jobs	

- Shroud Storm
	- Planets:
		- +25% Telepath output
		- -5% (-0%) Stability
		- Uncolonized habitable planets are terraformed
		- Uninhabitable planets are terraformed into one of the following:
			- Broken World with a 1-5 Alloys deposit
			- Shattered World with a 1-5 Minerals deposit
			- Shrouded World with a 1-5 Zro deposit
			- Nanite World with a 1 Nanites deposit
		- +15% (+5%) job upkeep
	- Ships:
		- Empire hasn't breached the Shroud:
			- +5% Evasion
		- Empire has breached the Shroud:
			- +10% Evasion
			- +15% Ship weapons damage
	- Aftermath:
		- +10%/20%/30% Psionic worker pop resource output
		- −2.5%/5%/7.5% Non-Psionic happiness

- Nexus Storm
	- Planets:
		- +1.2 monthly devastation
	- Ships:
		- Disables shield regen
		- Disables armor regen
		- Disables hull regen
		- Deals 60 damage to ships with above 20% health
	- Aftermath:
		- Max severity effect of any of the other storm types

# Compatibility
This mod only overwrites files related to cosmic storms, so it should generally be compatible with other mods ^-^

common\resolutions\04_resolutions_cosmic_storms_dlc.txt
- resolution_cosmic_storms_shared_knowledge
- resolution_cosmic_storms_shared_knowledge_repeal
- resolution_cosmic_storms_protection_initiative
- resolution_cosmic_storms_protection_initiative_repeal
- resolution_cosmic_storms_galactic_management
- resolution_cosmic_storms_galactic_management_repeal
- resolution_cosmic_storms_utilization_protocols
- resolution_cosmic_storms_utilization_protocols_repeal
- resolution_cosmic_storms_manipulation_mandate
- resolution_cosmic_storms_manipulation_mandate_repeal
- resolution_cosmic_storms_advanced_storm_studies
- resolution_cosmic_storms_advanced_storm_studies_repeal
- resolution_cosmic_storms_galactic_emergency_relief
- resolution_cosmic_storms_galactic_emergency_relief_repeal
- resolution_cosmic_storms_storm_encouragement_mandate
- resolution_cosmic_storms_storm_encouragement_mandate_repeal
- resolution_cosmic_storms_control_restrictions
- resolution_cosmic_storms_control_restrictions_repeal
- resolution_cosmic_storms_preservation_initiative
- resolution_cosmic_storms_preservation_initiative_repeal

common\scripted_variables\07_scripted_variables_cosmic_storms.txt
- cosmic_storm_base_monthly_devastation
- shroud_storm_evasion
- shroud_storm_damage
- nexus_storm_spawn_chance
- particle_storm_unity_per_ship
- gravity_storm_dmg_malus

common\static_modifiers\21_static_modifiers_cosmic_storms.txt
- electric_storm_aftermath_modifier_severity_1
- electric_storm_aftermath_modifier_severity_2
- electric_storm_aftermath_modifier_severity_3
- particle_storm_aftermath_modifier_severity_1
- particle_storm_aftermath_modifier_severity_2
- particle_storm_aftermath_modifier_severity_3
- gravity_storm_aftermath_modifier_severity_1
- gravity_storm_aftermath_modifier_severity_2
- gravity_storm_aftermath_modifier_severity_3
- magnetic_storm_aftermath_modifier_severity_1
- magnetic_storm_aftermath_modifier_severity_2
- magnetic_storm_aftermath_modifier_severity_3
- solar_storm_aftermath_modifier_severity_1
- solar_storm_aftermath_modifier_severity_2
- solar_storm_aftermath_modifier_severity_3
- celestial_storm_aftermath_modifier_severity_1
- celestial_storm_aftermath_modifier_severity_2
- celestial_storm_aftermath_modifier_severity_3
- shroud_storm_aftermath_modifier_severity_1
- shroud_storm_aftermath_modifier_severity_2
- shroud_storm_aftermath_modifier_severity_3

common\storm_types\00_storm_types.txt
- electric_storm
- particle_storm
- gravity_storm
- magnetic_storm
- solar_storm
- celestial_storm
- shroud_storm
- nexus_storm

events\cosmic_storm_events_1.txt
- cstorms.1050
- cstorms.1100

localisation\english\cosmic_storms_l_english.yml
- particle_storm_fleet_tt
- gravity_storm_consumer_goods_upkeep_tt
- gravity_storm_energy_upkeep_tt
- gravity_storm_ship_tt
- electric_storm_aftermath_modifier_tooltip 
- particle_storm_aftermath_modifier_tooltip
- gravity_storm_aftermath_modifier_tooltip
- magnetic_storm_aftermath_modifier_tooltip
- solar_storm_aftermath_modifier_tooltip
- celestial_storm_aftermath_modifier_tooltip
- shroud_storm_aftermath_modifier_tooltip

common\technology\00_cosmic_storm_tech.txt
- tech_storm_manipulation