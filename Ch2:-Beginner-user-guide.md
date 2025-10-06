_Journey of a thousand miles begins with single step._

---

![Panel](https://github.com/XVs32/kcauto_custom/assets/16824564/0d582a36-60fb-4e18-b660-4b4c84a5cb18)


* Move around
  * Arrow key
* Confirm/Select
  * Enter key
* Exit
  * Esc key
---
### Expedition
![image](https://github.com/XVs32/kcauto_custom/assets/16824564/2846046b-4800-4e67-8a3b-eb8bea06a706)

The expedition sets are locate in `.\data\expedition\expedition_preset.json`
You can change the expedition Id as needed.
```
{
               #2(長距離練習航海)        #3(警備任務)     #6(防空射撃演習)
  "active":         [[2],                 [3],              [6]],
  "passive":      [[5],[21],[38]],
  "overnight":    [[11],[24],[38]],
  "user":  [[],[],[21]]
}
```

Auto assign is not available in beginner guide, please select `disable` here.  
![image](https://github.com/XVs32/kcauto_custom/assets/16824564/d2e35af7-314a-4226-9a1b-ede83bd1926f)

---
### Combat

![image](https://user-images.githubusercontent.com/16824564/236396966-32b58de4-0aaa-481e-a2fc-f31213592a8d.png)

#### Manual sortie mode
First, select your map with arrow key.  
![image](https://user-images.githubusercontent.com/16824564/236397921-9c79af0b-1edb-44b3-a0ee-8609d54b790a.png)  
Then select your kancolle in-game fleet preset(select `disable` to use the current fleet).  
![image](https://user-images.githubusercontent.com/16824564/236398074-ffff1651-e646-4331-979f-ca4c4d9873bf.png)  

#### Akashi repair
After selecting `disable(akashi mode)` in sortie menu,  
you could choose to turn on akashi repair.  
(you need an akashi kai to use this)  
![image](https://user-images.githubusercontent.com/16824564/236397397-689805f8-bfb5-4034-b5b1-14f11d9ce40c.png)

---

### PVP
Disalbe pvp or select the kancolle in-game fleet preset for pvp  
![image](https://user-images.githubusercontent.com/16824564/236402275-ee8a1fc6-812c-4208-bbfa-f0f6629a035b.png)

---

### Scheduler

![image](https://user-images.githubusercontent.com/16824564/236401065-96636c78-fcc9-476f-89bb-690e27a17657.png)

#### End time
The time to shutdown kcauto_custom(select the time with arrow key)  
(you should never run kcauto_custom 7/24)

![image](https://user-images.githubusercontent.com/16824564/236399553-8897a4ec-7d5c-4977-a039-752925a18fe7.png)

#### Sortie count
After the specified number of sorties, kcauto_custom will stop sortie.  
(select the sortie count with arrow key)  
![image](https://user-images.githubusercontent.com/16824564/236400038-03892b63-9cc9-4442-a490-2ce8ca0396c1.png)

---

### Quest panel (COMING SOON)

<img width="445" height="340" alt="image" src="https://github.com/user-attachments/assets/2fe76be4-ce87-40e1-a4a5-612383a8a72b" />

Press `?` (shift + /) key in home page,  
you can select what quest kcauto_custom will attempt to finish,  
press `?` again to leave quest panel

---

### Start kcauto_custom

Select log panel, and reload your config.  
![image](https://user-images.githubusercontent.com/16824564/236402505-1eade161-ca58-4ab4-80da-7f9d7ff4bbc1.png)  
![image](https://user-images.githubusercontent.com/16824564/236402785-c0cd0858-cbad-41be-8c83-500a2e99003c.png)


***For Windows user:***  
There are reports show that kcauto_custom does not work well with `chrome_driver` mode on Windows.  
It is recommended to switch to `direct_control` mode if you are on Windows.

**How to:**  
1. Run kcauto_custom once
2. Close kcauto_custom
3. Open `configs/config_cui.json`
4. Edit `"general.interaction_mode": "chrome_driver",` => `"general.interaction_mode": "direct_control",`
5. Save and close



