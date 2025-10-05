# This function is basically ABANDONED 
since `XX mode: auto` are getting stable in latest version,  
it is recommended to update to latest version and switch to Noro6 for kcauto_custom's related fleet/equipment management

---

Equipment save point save your current equipment usage.  
kcauto_custom can load the save file later to reload the equipment you had on your ship.


This is particularly useful for the tidy up after event,  
you can save your regular equipment set before event, shuffle your equipment during event,  
then let kcauto_custom restore it for you after the event.

*PS. This is basically a by-product of me learning how to handle equipment in kancolle,  
with the knowledge here, I can finally work on `Expedition mode: Auto` again.  
as always, any bug report is appreciated.*

---

### Save

*Nah, I am not making you set up yet another config file XD*

Use ```--save-equipment``` to save the current equipment usage status
```
#Linux
./kcauto.bin --save-equipment

#Windows
.\kcauto.exe --save-equipment
```

```
$ ./kcauto.bin --save-equipment
[2024-02-30 00:00:00] Initializing kcauto.
[2024-02-30 00:00:00] Config successfully loaded.
...
[2024-02-30 00:00:00] Equipment list saved at data/equipment/XX-XX-2024-XX-XX-XX.json
```

Feel free to change the name of your save file.

---

### Load

Use `--load-equipment <save file>` to load your save file
```
#Linux
./kcauto.bin --load-equipment <save file>

#Windows
.\kcauto.exe --load-equipment <save file>
```
note that you don't need the `.json` here
