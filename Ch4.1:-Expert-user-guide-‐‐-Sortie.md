So... apparently noro6 can't full fill your need...  
sure, here is what you need.  
In expert guide, you will learn how to play with various config file in order to fine tune kcauto_custom behaviour.

---

## Before you read
There is a User config wiki page in [Ch5:-Configuration-File](https://github.com/XVs32/kcauto_custom/wiki/Ch5:-Configuration-File)  
You can find the explain for each option in user config  
Check that out if you find yourself surrounded by unknown options

---

# Map specified Sortie setting (combat.override)

In most cases, kcauto_custom sortie with the same general logic.  
* Diamond for anti-air
* Line Abreast for anti-sub
* Vanguard instead of Line Ahead during event
* Get into night battle against boss for rank S result
* etc.

Though in some others maps, we do need to:
* Select node (ex. In 5-3, we select node K to node O) 
* Setup lbas (ex. In 6-4, 6-5, 7-4 etc.)
* Attempt using Nelson touch
* Attempt using smoke 
* etc.

Issue is those settings are not gonna work for other maps, and the map specified setting is here to help.

---

### What if I don't need this?
Set `combat.override` in your config to `true`.  
Your kcauto works the same as before.

---

There are 3 levels of Sortie settings:
1. User config(Your normal config, `configs/config_cui.json` if you're using CUI)
2. Default `data/config/combat/default.json` (Default sortie config for general map)
3. Map specified setting (ex.`data/config/combat/B-4-5.json`)(Sortie config made for specific map)

The priority here is `User config` < `Default` < `Map specified` 
And you can define `enabled`, `fleet_presets` and `sortie_map` from User config ***ONLY***(show as STATIC in the following pic).
![image](https://github.com/XVs32/kcauto_custom/assets/16824564/0ee2f28f-7b6a-43cf-90bd-906f016da836)

Feel free to edit or add configs under `data/config/combat`.  
As long as `combat.override` in your own config is set to `false`, 
kcauto will read the corresponding setting automatically. 

---
