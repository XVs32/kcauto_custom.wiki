# `Sortie mode: Auto`
In short, `Sortie mode: Auto` could finish daily, weekly and monthly quest fully automated

It brings you a highly automated experience:
1. kcauto-custom picks an available quest for you
2. It loads the preset you defined in the config file
3. It sorties to the map which requested from the quest

![螢幕擷取畫面 2023-07-18 201424](https://github.com/XVs32/kcauto_custom/assets/16824564/ff936392-14e8-4100-87bb-e61ca7abda60)

On the other hand, the setup is a bit more complicated, you will have to tell kcauto-custom a few things
1. Fleet preset: What ship combo you want to use in a map (ex. In 1-5, I would want 4DEs)
2. Ship pool: What ship to use (ex. You need 4 DEs, so which DEs in your port?)
3. Quest pool: What quest you want to do

With that said, let's begin~

### Dependece
Since kcauto-custom has to track the progress of a quest, [KC3](https://chrome.google.com/webstore/detail/kancolle-command-center-%E6%94%B9/hkgmldnainaglpjngpajnnjfhpdjkohh) is needed for `Sortie mode: Auto` to work.

By the way, KC3 is an awesome plug-in, highly recommend installing it if you haven't done so.

For old user: The DMM logo is not a must for kcauto_custom anymore, you can now apply your own css code again

## Config setup
There are three files you will need to setup in this tutorial, they are all locate in ```configs/template``` folder:
1. fleet_preset_first_try.json
2. ship_pool_first_try.json
3. advance-2-1.json

Let's start with ```fleet_preset_first_try.json```  
Well it's kinda simple
```
                         The #1 ship          The SECOND CVL in your config, we will talk about it later 
                              |                            |
                              V                            V
	"2-1":	[{"type":"CVL","id":0}, {"type":"CVL","id":1}, {"type":"CLT","id":0}, {"type":"DD","id":0}, {"type":"DD","id":1}, {"type":"DD","id":2}],
	  ^                                       ^
	  |                                       |
The map for this preset              It is a small aircraft carrier
	
```
That's it, not difficult but it is tedious when you have to set this up for every map, the good news is you could put it right once and for all.  
Let's focus on map 2-1 for now.


Next one is ```ship_pool_first_try.json```  
You will need to tell kcauto which ship you want to send,  
the id is unique for every single ship so you will have to find it out yourself.  
Remember KC3? The plug-in could show you the id like this:  
![](https://i.imgur.com/JgeJnOA.png)  
So the id of this inazuma is ```4```  
Now we could fill in the ```ship_pool_first_try.json```  
```
{	
          The id of your ship, This ship will be the {"type":"DD","id":0} in fleet_preset_first_try.json
                  |
		  V
	"DD":   [ 4, 1111, 1111],
	"DD_NAME":["inazuma","時雨 改二","夕立"],
                       ^
		       |
              The name of your ship
	      It does NOT affect kcauto so whatever name you like
}
```

There you go, fill in the rest in ```ship_pool_first_try.json``` then take a look in ```advance-2-1.json```  
There is nothing you will need to change in this file:  
```
	"combat.enabled":	true,
	"combat.sortie_map":	"2-1",        #The map we are going to
	"combat.fleet_mode":	"standard",
	...
	...
	"combat.fleet_presets":	["auto"],     #The fleet preset we use
```

Now, rename ```fleet_preset_first_try.json``` => ```fleet_preset.json```  
and ```ship_pool_first_try.json``` =>  ```ship_pool.json```.  
Replace the ```ship_pool.json``` and ```fleet_preset.json``` in ```configs``` (DO NOT forget to backup)  
then run ```python kcauto --cli --cfg template/advance-2-1```

kcauto-custom should now load the ships you defined and go for 2-1!

---

## `Sortie mode: Auto` -- quest handling

Now we have tell kcauto-custom what ship to use, but how do kcauto-custom run those daily, weekly quests automatically?

**Long story short**: Use ```"combat.sortie_map":    "auto"``` in your config file, that's it!

**Long story long**:  
There are 3 files that would affect the behavior of quest & map picking (usually you don't have to edit them):
1. Your config file
2. ```data/quest/quest.json```
3. ```data/quest/quest_priority.json```

Let's take a look into the config file first:
```json!
	"quest.enabled":	true,       #Enable the quest module
	"quest.quests":	["Bd1", "Bd2", "Bd3", "Bd4", "Bd5", "Bd6", "Bd7", "Bd8", "Bw1", "Bw2", "Bw3", "Bw4", "Bw5", "Bw7", "Bw8", "Bw9", "Bw10", "Bm2", "Bm3", "Bm4", "Bm5", "Bm6", "Bm8", "Bq1", "Bq3", "Bq4", "Bq8", "Bq9", "Bq10", "Bq11", "Bq12", "C2", "C3", "C4", "C8", "C16", "C29", "D2", "D3", "D4", "D9", "D11", "D22", "D24", "E3", "E4", "F5", "F6", "F7", "F8"]
	# The quest that kcauto-custom will attempt to finish
```
kcauto-custom will only handle the quests mentioned in `quest.quests`, you could remove those you don't want to finish, though it is not recommend to add any quest into it.  
(Since there are quest that `Sortie mode: Auto` cannot handle at the moment)

Next one is ```data/quest/quest.json```, this file contains the details of a quest. Again, usually you wouldn't want to edit it.
```json!

  "Bd1": {                         #The quest name
    "id": 201,                     #The quest ID
    "type": "daily",               #The quest type
    "intervals": [1, 0, 0],        #Intervals between kcauto-custom checking if the quest is finished, with the order as [sortie, pvp, expedition]
    "recommended_map": ["1-1"]     #The map which kcauto-custom will sortie to if no info could gather from KC3
  }

```

The last one is ```data/quest/quest_priority.json```, it defines what quest kcauto-costom will prioritizes when user is in auto sortie_map mode (```"combat.sortie_map":	"auto"```)
```json!
{
  "daily":      ["Bd5","Bd4","Bd6","Bd8"],
  "weekly":     ["Bw2","Bw5",...,"Bw10"],
  "monthly":    ["Bm1","Bm2",...,"Bm7","Bm8"],
  "quarterly":  ["Bq1","Bq2",...,"Bq12","Bq13"],
  "yearly":     ["By1","By2",...,"By12","By13"],
  "low_priority":    ["Bw1","Bw3",...,"Bd2","Bd3"]
}
```

The priority here is `daily` > `weekly` > `monthly` > `quarterly` > `yearly` > `low_priority`


Finally, let's take a look into `configs/template/fleet_preset_idea.json`, this file shows you some ideas of fleet presets in different maps.
```json!
	"2-5-Bm1":	[{"type":"BBV","id":0}, {"type":"Myoko","id":0}, {"type":"Nachi","id":0}, {"type":"Haguro","id":0}, {"type":"CAV","id":0}, {"type":"CAV","id":1}],
	
	"1-4-Bm3":	[{"type":"CL","id":0}, {"type":"CL","id":1}, {"type":"DD","id":0}, {"type":"DD","id":1}, {"type":"DD","id":2}, {"type":"DD","id":3}],
```

The `Bm1` and `Bm3` here means the preset is specially made for the quest, that way when kcauto go for `Bm1`, it would pick the preset in `2-5-Bm1` first, instead of the normal `2-5` preset.

---

## Use `Sortie mode: Auto` in kcauto_cui

After you setup all the configs needed for `Sortie mode: Auto`,  
you can use this from kcauto_cui

![image](https://user-images.githubusercontent.com/16824564/236405886-2115dcdd-35b7-4d0c-8e09-71c09bc51595.png)

---

# `Expedition mode: Auto`

`Expedition mode: Auto` is a self balance exp mode,  
kcauto rank the expeditions, those balance resources more efficiently will result in higher rank.  
kcauto will then assign & load the ships for expedition.  

![螢幕擷取畫面 2023-07-18 201424](https://github.com/XVs32/kcauto_custom/assets/16824564/73eb9af6-546d-4924-9238-d907666d6557)

## Modes
There are 5 modes in `Expedition mode: Auto`:
1. `Active`: Non-stop expedition
2. `Passive`: 3-hour interval expedition
3. `Overnight`: 8-hour interval expedition
4. `auto`: Use `active` when combat module is enabled, `passive` if combat module is disabled
5. `user`: User defined exp set, you can still enable auto ship assign, designed for finishing expedition quest

## Ship pool
Same as combat module, ship pool is defined in ```ship_pool.json```.  
*You will have to set this up yourself.*

```json=
"EXP_3LC_DD":	    [1111, 1111, 1111],                      //DD which is loaded with 3 landing crafts
"EXP_3LC_DD_NAME":  ["霞", "三日月", "村雨"],
"EXP_3DC_DD":	    [1111, 1111, 1111, 1111, 1111, 1111],    //DD which is loaded with 3 Drum Canister
"EXP_3DC_DD_NAME":  ["曉", "響", "雷", "電", "朝雲", "秋雲"],
"EXP_2DC_DD":	    [1111, 1111, 1111, 1111],                //DD which is loaded with 2 Drum Canister
"EXP_2DC_DD_NAME":  ["黑潮", "荒潮", "潮", "朝潮"], 
"EXP_DD":	    [1111],                                  //Normal DD
"EXP_DD_NAME":	    ["春雨"],

"EXP_4LC_CL":	    [1111],                                  //CL which is loaded with 4 landing crafts
"EXP_4LC_CL_NAME":  ["鬼怒"],
"EXP_3LC_CL":	    [1111],                                  //CL which is loaded with 3 landing crafts
"EXP_3LC_CL_NAME":  ["perth"],
"EXP_CL":           [1111, 1111],                            //Normal CL
"EXP_CL_NAME":	    ["由良", "大淀"],
```

## Ship assign
You can enable ship assign by selecting `auto`.

![螢幕擷取畫面 2023-07-18 194649](https://github.com/XVs32/kcauto_custom/assets/16824564/bd1a9f45-191d-41b4-9b4e-819417b3534e)

The relationship between exp mode and ship assign is list in the following table:  
![image](https://github.com/XVs32/kcauto_custom/assets/16824564/b98afed2-cc00-4cab-b0ee-29f7497a061b)


## Cautious
This is only an early version of `expedition mode: auto`, and I do have plans for future updates.  
Here are somethings you might want to keep in mind when you enable this function.  
1. `expedition mode: auto` does skip an expedition if it cannot manage to assign a valid fleet for it, so you ***don't*** have to make sure your ship pool can handle every single expedition.
2. It is recommended to put in at least a few CL and DD for expeditions such as 2, 5, 21, 37, 38 etc.
3. `expedition mode: auto` does ***not*** check level requirement for an expedition for now. Therefore, it is not a good idea to put Lv1 ships into the ship pool.
4. `expedition mode: auto` ***does*** handle Drum Canister requirement.
5. `expedition mode: auto` ***does*** handle landing crafts bonus when available.
6. `expedition mode: auto` picks the expedition set on startup only.
7. When a fleet switch is needed, `expedition mode: auto` would wait for all fleets to return before starting the fleet switch process.
8. `expedition mode: auto` can only handle expedition 1~40 (for now), which means it cannot run expeditions like A1, B6 etc.
