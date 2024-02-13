Equipment save point generate a list of equipped equipment for each of your ship.  
kcauto_custom can read this file later to reload the equipment you had on your ship.


This is particularly useful for the tidy up after event,  
you can save your regular equipment set before event, shuffle your equipment during event,  
then let kcauto_custom restore it for you after the event.

---

### Save

*Nah, I am not making you set up yet another config file XD*

Use the following command to save the current equipment usage status
```
python3.7 kcauto --save-equipment
```

---

### Load

Use the following command to save the current equipment usage status
```
python3.7 kcauto --load-equipment <save file>
```
note that you don't need the `.json` for <save file>
