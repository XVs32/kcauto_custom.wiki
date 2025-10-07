*No more daily factory quest, easy*

---

**Factory module automatically handle daily develop and construction for you.**

**(COMING SOON)**  
The factory panel could be open with `"` key (`shift` + `'`) in home page.  
User could setup construction and development recipe here.  
Press `"` key again to leave.

<img width="353" height="152" alt="image" src="https://github.com/user-attachments/assets/a2cda817-0ee3-4f5c-a9e5-833ec66384b4" />

---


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