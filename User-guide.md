## Beginner

![Panel](https://user-images.githubusercontent.com/16824564/236372554-dd46efde-41bf-46c1-bfbb-9e0a07be90ec.png)

* Move around
  * Arrow key
* Confirm/Select
  * Enter key
* Exit
  * Esc key
---
### Expedition
![image](https://user-images.githubusercontent.com/16824564/236372822-ce3c53e8-d0e5-4a60-87e5-b1acc260ff8c.png)  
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
---
### Combat

![image](https://user-images.githubusercontent.com/16824564/236396966-32b58de4-0aaa-481e-a2fc-f31213592a8d.png)

#### Manual sortie mode
First, select your map with arrow key.  
![image](https://user-images.githubusercontent.com/16824564/236397921-9c79af0b-1edb-44b3-a0ee-8609d54b790a.png)  
Then select your fleet preset(select `disable` to use the current fleet).  
![image](https://user-images.githubusercontent.com/16824564/236398074-ffff1651-e646-4331-979f-ca4c4d9873bf.png)  

#### Akashi repair
After selecting `disable(akashi mode)` in sortie menu,  
you could chooses to turn on akashi repair.  
(you need an akashi kai to use this)  
![image](https://user-images.githubusercontent.com/16824564/236397397-689805f8-bfb5-4034-b5b1-14f11d9ce40c.png)

---

### PVP
Disalbe pvp or select the fleet preset for pvp  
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

### Start kcauto_custom

Select log panel, and reload your config.  
![image](https://user-images.githubusercontent.com/16824564/236402505-1eade161-ca58-4ab4-80da-7f9d7ff4bbc1.png)  
![image](https://user-images.githubusercontent.com/16824564/236402785-c0cd0858-cbad-41be-8c83-500a2e99003c.png)

