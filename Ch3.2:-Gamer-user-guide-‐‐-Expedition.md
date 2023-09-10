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