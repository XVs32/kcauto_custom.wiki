So... you don't want to stuck with those basic in `kcauto_cui`,  
sure, here is what you need.
This guide will walk you through the elements present in the config file and explain their functions.

# Config setting flow(WIP)

![image](https://github.com/XVs32/kcauto_custom/assets/16824564/6bd97995-62ba-4692-9c68-7b81315ecfbc)

# Basic
There are 5 basic configs in the ```configs/template``` folder:
1. basic-1-1.json: Sortie to 1-1 with your current #1 fleet
```
	"combat.enabled":	true,             #Enable the combat module
	"combat.sortie_map":	"1-1",            #The map you want to go
	"combat.fleet_mode":	"standard",       #The fleet mode, could be "stf", "strike", "tcf" or "ctf" in event
...
...
	"combat.retreat_limit":	4,                 #Retreat if any ship is heavily damaged (3: medium damage, 2:Minor damage, 1:scratch damage)
	"combat.repair_limit":	2,                 #Repair a ship if it is Minor damaged 
	"combat.repair_timelimit_hours":	2, #Use a bucket if a repair takes more than 2 hrs
	"combat.repair_timelimit_minutes":	0,
...
...
	"combat.fleet_presets":	[],           #The fleet preset you want to use in combat(ex. 1 or 2 or 3 etc.)
```
2. basic-exp.json: Expedition to #1, #2 and #3
```
	"expedition.enabled":	true,         #Enable the expedition module
	"expedition.fleet_2":	[1],          #Go for #1(練習航海) expedition
	"expedition.fleet_3":	[2],          #Go for #2(長距離練習航海) expedition
	"expedition.fleet_4":	[3],          #Go for #3(警備任務) expedition
```
3. basic-factory.json: Finish the daily develop and ship building quest for you  
~~***This thing is gonna break if your port is full***, I will fix it but in the meantime, just be careful if you turn this on.~~  
Fixed in latest version(2023/05/05)

```
	"factory.enabled":	true,                         #Enable the factory module
	"factory.develop_secretary": 0,                       #The ID of your secretary ship for develop (0 for disable)
	"factory.develop_recipe":	[10, 10, 10, 10],     #The develop recipe
	"factory.build_secretary": 0,                         #The ID of your secretary ship for construction (0 for disable)
	"factory.build_recipe":	[30, 30, 30, 30],             #The ship build recipe
```
4. basic-pvp.json: Finish the daily pvp for you
```
	"pvp.enabled":	true,               #Enable the pvp module
	"pvp.fleet_preset":	1,          #The fleet preset you want to use in pvp(ex. 1 or 2 or 3 etc.)
```
5. basic-akashi.json: Call akashi to fix your ships  
***You will need an akashi kai to use this module***, or you could change the "187" => "182" if you only have an **akashi**.
```
	"ship_switcher.enabled":	true,                     #Enable the ship_switcher module (auto akashi repair is base on this module)
	"ship_switcher.slots":	{
		"1":	"morale:!=:0|ship:187:>=:1:>=:0:!=:0::",  #Put akashi kai to the #1 slot
                                                                  #"2"~"6": Put a ship under Minor damage to the slot
         	"2":	"damage:==:0,damage:>=:3|class:1:!=:1:==:1:!=:0::,class:1:!=:1:==:2:!=:0::,class:2:!=:1:==:1:!=:0::,class:2:!=:1:==:2:!=:0::,class:3:!=:1:==:1:!=:0::,class:3:!=:1:==:2:!=:0::,class:4:!=:1:==:1:!=:0::,class:4:!=:1:==:2:!=:0::,class:5:!=:1:==:1:!=:0::,class:5:!=:1:==:2:!=:0::,class:6:!=:1:==:1:!=:0::,class:6:!=:1:==:2:!=:0::,class:7:!=:1:==:1:!=:0::,class:7:!=:1:==:2:!=:0::,class:8:!=:1:==:1:!=:0::,class:8:!=:1:==:2:!=:0::,class:9:!=:1:==:1:!=:0::,class:9:!=:1:==:2:!=:0::,class:10:!=:1:==:1:!=:0::,class:10:!=:1:==:2:!=:0::,class:11:!=:1:==:1:!=:0::,class:11:!=:1:==:2:!=:0::,class:13:!=:1:==:1:!=:0::,class:13:!=:1:==:2:!=:0::,class:14:!=:1:==:1:!=:0::,class:14:!=:1:==:2:!=:0::,class:16:!=:1:==:1:!=:0::,class:16:!=:1:==:2:!=:0::,class:17:!=:1:==:1:!=:0::,class:17:!=:1:==:2:!=:0::,class:18:!=:1:==:1:!=:0::,class:18:!=:1:==:2:!=:0::,class:19:!=:1:==:1:!=:0::,class:19:!=:1:==:2:!=:0::,class:20:!=:1:==:1:!=:0::,class:20:!=:1:==:2:!=:0::,class:21:!=:1:==:1:!=:0::,class:21:!=:1:==:2:!=:0::,class:22:!=:1:==:1:!=:0::,class:22:!=:1:==:2:!=:0::",
		"3":	"damage:==:0,damage:>=:3|class:1:!=:1:==:1:!=:0::,class:1:!=:1:==:2:!=:0::,class:2:!=:1:==:1:!=:0::,class:2:!=:1:==:2:!=:0::,class:3:!=:1:==:1:!=:0::,class:3:!=:1:==:2:!=:0::,class:4:!=:1:==:1:!=:0::,class:4:!=:1:==:2:!=:0::,class:5:!=:1:==:1:!=:0::,class:5:!=:1:==:2:!=:0::,class:6:!=:1:==:1:!=:0::,class:6:!=:1:==:2:!=:0::,class:7:!=:1:==:1:!=:0::,class:7:!=:1:==:2:!=:0::,class:8:!=:1:==:1:!=:0::,class:8:!=:1:==:2:!=:0::,class:9:!=:1:==:1:!=:0::,class:9:!=:1:==:2:!=:0::,class:10:!=:1:==:1:!=:0::,class:10:!=:1:==:2:!=:0::,class:11:!=:1:==:1:!=:0::,class:11:!=:1:==:2:!=:0::,class:13:!=:1:==:1:!=:0::,class:13:!=:1:==:2:!=:0::,class:14:!=:1:==:1:!=:0::,class:14:!=:1:==:2:!=:0::,class:16:!=:1:==:1:!=:0::,class:16:!=:1:==:2:!=:0::,class:17:!=:1:==:1:!=:0::,class:17:!=:1:==:2:!=:0::,class:18:!=:1:==:1:!=:0::,class:18:!=:1:==:2:!=:0::,class:19:!=:1:==:1:!=:0::,class:19:!=:1:==:2:!=:0::,class:20:!=:1:==:1:!=:0::,class:20:!=:1:==:2:!=:0::,class:21:!=:1:==:1:!=:0::,class:21:!=:1:==:2:!=:0::,class:22:!=:1:==:1:!=:0::,class:22:!=:1:==:2:!=:0::",
		"4":	"damage:==:0,damage:>=:3|class:1:!=:1:==:1:!=:0::,class:1:!=:1:==:2:!=:0::,class:2:!=:1:==:1:!=:0::,class:2:!=:1:==:2:!=:0::,class:3:!=:1:==:1:!=:0::,class:3:!=:1:==:2:!=:0::,class:4:!=:1:==:1:!=:0::,class:4:!=:1:==:2:!=:0::,class:5:!=:1:==:1:!=:0::,class:5:!=:1:==:2:!=:0::,class:6:!=:1:==:1:!=:0::,class:6:!=:1:==:2:!=:0::,class:7:!=:1:==:1:!=:0::,class:7:!=:1:==:2:!=:0::,class:8:!=:1:==:1:!=:0::,class:8:!=:1:==:2:!=:0::,class:9:!=:1:==:1:!=:0::,class:9:!=:1:==:2:!=:0::,class:10:!=:1:==:1:!=:0::,class:10:!=:1:==:2:!=:0::,class:11:!=:1:==:1:!=:0::,class:11:!=:1:==:2:!=:0::,class:13:!=:1:==:1:!=:0::,class:13:!=:1:==:2:!=:0::,class:14:!=:1:==:1:!=:0::,class:14:!=:1:==:2:!=:0::,class:16:!=:1:==:1:!=:0::,class:16:!=:1:==:2:!=:0::,class:17:!=:1:==:1:!=:0::,class:17:!=:1:==:2:!=:0::,class:18:!=:1:==:1:!=:0::,class:18:!=:1:==:2:!=:0::,class:19:!=:1:==:1:!=:0::,class:19:!=:1:==:2:!=:0::,class:20:!=:1:==:1:!=:0::,class:20:!=:1:==:2:!=:0::,class:21:!=:1:==:1:!=:0::,class:21:!=:1:==:2:!=:0::,class:22:!=:1:==:1:!=:0::,class:22:!=:1:==:2:!=:0::",
		"5":	"damage:==:0,damage:>=:3|class:1:!=:1:==:1:!=:0::,class:1:!=:1:==:2:!=:0::,class:2:!=:1:==:1:!=:0::,class:2:!=:1:==:2:!=:0::,class:3:!=:1:==:1:!=:0::,class:3:!=:1:==:2:!=:0::,class:4:!=:1:==:1:!=:0::,class:4:!=:1:==:2:!=:0::,class:5:!=:1:==:1:!=:0::,class:5:!=:1:==:2:!=:0::,class:6:!=:1:==:1:!=:0::,class:6:!=:1:==:2:!=:0::,class:7:!=:1:==:1:!=:0::,class:7:!=:1:==:2:!=:0::,class:8:!=:1:==:1:!=:0::,class:8:!=:1:==:2:!=:0::,class:9:!=:1:==:1:!=:0::,class:9:!=:1:==:2:!=:0::,class:10:!=:1:==:1:!=:0::,class:10:!=:1:==:2:!=:0::,class:11:!=:1:==:1:!=:0::,class:11:!=:1:==:2:!=:0::,class:13:!=:1:==:1:!=:0::,class:13:!=:1:==:2:!=:0::,class:14:!=:1:==:1:!=:0::,class:14:!=:1:==:2:!=:0::,class:16:!=:1:==:1:!=:0::,class:16:!=:1:==:2:!=:0::,class:17:!=:1:==:1:!=:0::,class:17:!=:1:==:2:!=:0::,class:18:!=:1:==:1:!=:0::,class:18:!=:1:==:2:!=:0::,class:19:!=:1:==:1:!=:0::,class:19:!=:1:==:2:!=:0::,class:20:!=:1:==:1:!=:0::,class:20:!=:1:==:2:!=:0::,class:21:!=:1:==:1:!=:0::,class:21:!=:1:==:2:!=:0::,class:22:!=:1:==:1:!=:0::,class:22:!=:1:==:2:!=:0::",
		"6":	"damage:==:0,damage:>=:3|class:1:!=:1:==:1:!=:0::,class:1:!=:1:==:2:!=:0::,class:2:!=:1:==:1:!=:0::,class:2:!=:1:==:2:!=:0::,class:3:!=:1:==:1:!=:0::,class:3:!=:1:==:2:!=:0::,class:4:!=:1:==:1:!=:0::,class:4:!=:1:==:2:!=:0::,class:5:!=:1:==:1:!=:0::,class:5:!=:1:==:2:!=:0::,class:6:!=:1:==:1:!=:0::,class:6:!=:1:==:2:!=:0::,class:7:!=:1:==:1:!=:0::,class:7:!=:1:==:2:!=:0::,class:8:!=:1:==:1:!=:0::,class:8:!=:1:==:2:!=:0::,class:9:!=:1:==:1:!=:0::,class:9:!=:1:==:2:!=:0::,class:10:!=:1:==:1:!=:0::,class:10:!=:1:==:2:!=:0::,class:11:!=:1:==:1:!=:0::,class:11:!=:1:==:2:!=:0::,class:13:!=:1:==:1:!=:0::,class:13:!=:1:==:2:!=:0::,class:14:!=:1:==:1:!=:0::,class:14:!=:1:==:2:!=:0::,class:16:!=:1:==:1:!=:0::,class:16:!=:1:==:2:!=:0::,class:17:!=:1:==:1:!=:0::,class:17:!=:1:==:2:!=:0::,class:18:!=:1:==:1:!=:0::,class:18:!=:1:==:2:!=:0::,class:19:!=:1:==:1:!=:0::,class:19:!=:1:==:2:!=:0::,class:20:!=:1:==:1:!=:0::,class:20:!=:1:==:2:!=:0::,class:21:!=:1:==:1:!=:0::,class:21:!=:1:==:2:!=:0::,class:22:!=:1:==:1:!=:0::,class:22:!=:1:==:2:!=:0::"
	},
```

# Table
## Combat Settings

- **combat.check_fatigue**: Determines whether kcauto should check ship fatigue during combat. *(boolean)*
- **combat.check_lbas_fatigue**: Determines whether kcauto should check LBAS (Land-Based Air Corps) fatigue during combat. *(boolean)*
- **combat.clear_stop**: Specifies whether kcauto should stop the combat when the map have been cleared. *(boolean)*
- **combat.enabled**: Enables or disables combat module. *(boolean)*
- **combat.fleet_mode**: Defines the fleet mode for combat. Possible values are "standard", "stf", "strike", "tcf" or "ctf". *(string)*
- **combat.fleet_presets**: Specifies the fleet presets for combat. *(list of strings)*
- **combat.lbas_group_1_nodes**: Defines the target nodes for LBAS Group 1. *(list of strings)*
- **combat.lbas_group_2_nodes**: Defines the target nodes for LBAS Group 2. *(list of strings)*
- **combat.lbas_group_3_nodes**: Defines the target nodes for LBAS Group 3. *(list of strings)*
- **combat.lbas_groups**: Specifies the LBAS groups which join the attack. *(list of strings)*
- **combat.node_formations**: Defines the formations for each combat node. *(list of strings)*
- **combat.node_night_battles**: Determines whether night battles should be performed at each combat node. *(list of booleans)*
- **combat.node_selects**: Defines the nodes to select for a choice node. *(list of strings)*
- **combat.node_smoke**: Defines the nodes for kcauto to attempt to use smoke. *(list of strings)*
- **combat.override**: This setting allows overriding default combat behavior. *(boolean)*
- **combat.port_check**: When this is enabled (true), kcauto will prevent the sortie from taking place if the port is full. (boolean)
- **combat.push_nodes**: If a node is defined in this list, kcauto will not retreat and instead force push over it.(***DANGER!!!!***) (list of strings)
- **combat.repair_bucket_threshold**: Defines the minimum bucket needed for kcauto to perform a bucket repair. (integer)
- **combat.repair_limit**: Defines the damage threshold at which kcauto will initiate repairs for a ship. (integer)
- **combat.repair_timelimit_hours**: Defines the maximum number of hours for which a ship can be under repair or kcauto will uss a bucket to finish the repair. (integer)
- **combat.repair_timelimit_minutes**: Defines the maximum number of minutes for which a ship can be under repair or kcauto will use a bucket to finish the repair. (integer)
- **combat.reserve_repair_dock**: Determines whether repair dock should be reserved for combat repairs. *(boolean)*
- **combat.retreat_limit**: If the damage of a ship exceeds the limit specified here, kcauto will initiate a retreat for that sortie.
- **combat.retreat_points**: Kcauto will initiate a retreat if the fleet reaches node(s) specified here.
- **combat.sortie_map**: Defines the sortie map for combat. *(string)*

## Event Reset Settings

- **event_reset.enabled**: Enables or disables event reset module. *(boolean)*
- **event_reset.farm_difficulty**: ~Specifies the difficulty level for a cleared event map~ Unknown, the author here do not understand how this work(2023/06/12). *(integer)*
- **event_reset.frequency**: Determines the frequency of event resets. *(integer)*
- **event_reset.reset_difficulty**: ~Specifies the difficulty level for an event map~ Unknown, the author here do not understand how this work(2023/06/12). *(integer)*

## Expedition Settings

- **expedition.enabled**: Enables or disables expedition module. *(boolean)*
- **expedition.fleet_2**: Specifies the expedition id for Fleet 2. *(list of integers)*
- **expedition.fleet_3**: Specifies the expedition id for Fleet 3. *(list of integers)*
- **expedition.fleet_4**: Specifies the expedition id for Fleet 4. *(list of integers)*

## Factory Settings

- **factory.build_recipe**: Defines the recipe for building ships in the factory. *(list of integers)*
- **factory.build_secretary**: Specifies the secretary ship ID for ship building in the factory. *(integer)*
- **factory.develop_recipe**: Defines the recipe for developing equipment in the factory. *(list of integers)*
- **factory.develop_secretary**: Specifies the secretary ship ID for equipment development in the factory. *(integer)*
- **factory.enabled**: Enables or disables factory-related module. *(boolean)*

## General Settings

- **general.chrome_dev_port**: Specifies the port number for Chrome DevTools. *(integer)*
- **general.interaction_mode**: Defines the interaction mode. Possible values are "chrome_driver" and "direct_control". *(string)*
- **general.jst_offset**: Specifies the JST (Japan Standard Time) offset. *(integer)*
- **general.paused**: ~Pause kcauto if set to true~ Not working, maybe this is never finished, the author here might fix this in the furture(2023/06/12). *(boolean)*

## Passive Repair Settings

- **passive_repair.enabled**: Enables or disables passive repair module. *(boolean)*
- **passive_repair.repair_threshold**: Specifies the repair threshold. *(integer)*
- **passive_repair.slots_to_reserve**: Specifies the number of slots to reserve for passive repair. *(integer)*

## PvP Settings

- **pvp.enabled**: Enables or disables PvP (Player vs. Player) module. *(boolean)*
- **pvp.fleet_preset**: Specifies the fleet preset for PvP battles. *(integer)*

## Quest Settings

- **quest.enabled**: Enables or disables quest-related module. *(boolean)*
- **quest.quests**: Specifies the quests to be completed. *(list of strings)*

## Scheduler Settings

- **scheduler.enabled**: Enables or disables scheduler module. *(boolean)*
- **scheduler.rules**: Defines the rules for scheduling tasks. *(list of strings)*

## Ship Switcher Settings

- **ship_switcher.enabled**: Enables or disables ship switching module. *(boolean)*
- **ship_switcher.slots**: Specifies the rules for ship switching. *(dictionary)*