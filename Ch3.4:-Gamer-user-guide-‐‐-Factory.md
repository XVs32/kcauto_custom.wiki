*Automation is good, so long as you know exactly where to put the machine*

*Standardization, not perfection, is the key to scale.*

# `Factory module`

---

**Factory module automatically handle daily develop and construction for you. Simple.**

To make sure user notice they have to setup `Factory module` before enabling it,  
factory module is **disabled by default**.  

You can enable it by editing your config file (`configs/config_cui.json` for CUI user),  
this can be done by changing `factory.enabled` to `true`.  
**Close the CUI panel before doing this, or else CUI might not notice the update you made.**

```json
    "factory.enabled": true,
```

*Enabling factory module*

## Factory panel

The factory panel could be open with `"` key (`shift` + `'`) in home page.  
User could setup construction and development recipe here.  
Press `"` key again to leave.

<img width="360" height="146" alt="image" src="https://github.com/user-attachments/assets/f0ebc274-7523-4655-97f3-a501cec4b9f5" />

*Factory panel*

User can setup the recipe and secretary ship for construction and development, respectively.  

The id of secretary ship can be found in KC3,  
it is the production id of the ship.  

![](https://i.imgur.com/JgeJnOA.png)  

*Production id show in KC3*

So the id of this inazuma is ```4```  

Now we could setup the secretary ship.   

<img width="359" height="149" alt="image" src="https://github.com/user-attachments/assets/b74b544e-fa01-4541-bb7f-666698054638" />  
<img width="358" height="150" alt="image" src="https://github.com/user-attachments/assets/682f8592-6982-47d2-bfac-315e3e4d78f0" />

*Specify secretary ship*

When secretary ship id is set to `0`,  
kcauto_custom would not switch secretary ship before commiting for construction or development.  

<img width="358" height="146" alt="image" src="https://github.com/user-attachments/assets/49628fd4-e7d7-45d2-9d83-abfaaad1a7fc" />

*Do not switch for specific secretary ship*

Press `"` key again to leave.

---


<img width="353" height="152" alt="image" src="https://github.com/user-attachments/assets/a2cda817-0ee3-4f5c-a9e5-833ec66384b4" />

Let's take a look into the config file.

```
    "factory.build_secretary": 123,    <= the production id of your ship
    "factory.build_recipe": [          <= the recipe for construction, sort as [fuel, ammo, steel, bauxite]
        30,
        30,
        30,
        30
    ],
    "factory.develop_secretary": 226,  <= the production id of your ship
    "factory.develop_recipe": [        <= the recipe for develop, sort as [fuel, ammo, steel, bauxite]
        10,
        251,
        250,
        150
    ],
    "factory.enabled": true,           <= factory module on/off switch
```

Basically that's it, note that factory module only gets activate when the related daily factory quest is available.