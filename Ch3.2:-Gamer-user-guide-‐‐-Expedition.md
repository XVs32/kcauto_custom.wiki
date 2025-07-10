# `Expedition mode: Auto`

# This page is under construction!!(2025/07/10)

`Expedition mode: Auto` is a fully automated expedition mode, it has the following features:
1. Head to expeditions required by quests 
2. Prioritize expeditions which balance resources more efficiently 
3. Organize and load a fleet to match the requirements of an expedition 
4. Handle Landing Craft and Drum Canisters requirements 
5. Load fleets base on Noro6 config if needed (for Combat Expeditions, for example) or provided (for example 30, 31, which needs 4 idle SS) 

![螢幕擷取畫面 2023-07-18 201424](https://github.com/XVs32/kcauto_custom/assets/16824564/73eb9af6-546d-4924-9238-d907666d6557)

## Modes
There are 5 modes in `Expedition mode: Auto`:
1. `Active`: Non-stop expedition
2. `Passive`: 3-hour interval expedition
3. `Overnight`: 8-hour interval expedition
4. `auto`: Use `active` when combat module is enabled, `passive` if combat module is disabled
5. `user`: User defined exp set, you can still enable auto ship assign, designed for finishing expedition quest

## Ship pool
~Same as combat module, ship pool is defined in ```ship_pool.json```.~  
~*You will have to set this up yourself.*~

No, you don't have to set up the ship pool anymore  
Any ship which matches ALL in the following:
1. NOT assigned in ANY config in Noro6
2. Locked 
![image](https://github.com/user-attachments/assets/5198fb72-ab68-4c9d-a692-f6c252069d18)

Are automatically assigned to EXP ship pool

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