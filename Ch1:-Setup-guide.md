## Common
_You need to do this no matter what_

* Run Chrome or Chromium with `debug` mode
  * Example: `chrome --remote-debugging-port=9222 --remote-allow-origins=*`  
(For Windows user: If you don't know how to start chrome with options, read [this](https://stackoverflow.com/a/56457835))  
(`--remote-allow-origins=*` is needed at the moment (2023/05/04)[ref](https://github.com/XVs32/kcauto_custom/issues/19)):
  * ***Use task manager to kill all chrome process if needed.***   
This debug instance of Chrome must be the *first* instance of Chrome run. If you have other Chrome windows open,  
close all of them before re-starting with `remote-debugging` enabled. 
  * How do I know if the `debug` mode is on?
    * :heavy_check_mark:Access `127.0.0.1:9222`, you should see a blank screen as follow:  
![Screenshot from 2023-05-04 22-34-30](https://user-images.githubusercontent.com/16824564/236221380-f2b52443-b2f7-4510-899f-c8582f431d12.png)  
    * :x:Kill ALL chrome process and retry if you see this:  
![Screenshot from 2023-05-04 22-28-56](https://user-images.githubusercontent.com/16824564/236221730-c5445cc8-b270-4cb9-b7d2-0ed4f892be56.png)  


* **For Linux(Ubuntu) users**:  
Wayland in Ubuntu does not work well with kcauto(and a lot of other stuffs, lol)  
You would want to run your Ubuntu with the good old X-windows  
![image](https://github.com/user-attachments/assets/696ed225-09da-4254-9a1c-956c4c1f87f9)



---

## Start Up
Pick one from **Beginner**, **Gamer** or **Developer**

### Beginner
_You have limited features but easiest installation._

* Windows
    * Double click `kcauto_cui.exe` 
* Linux
    * Run `./kcauto_cui`

That's it!

### Gamer
_A bit more complicated but full access to all features._
* Windows
    * run `.\kcauto_cui.exe` in Powershell for better user experience
    * or, run `.\kcauto.exe --cfg <your_config_name>` to specify your own config file  
      (note that you do not need to add `.json` here)
* Linux
    * Run `./kcauto_cui`
    * or, run `./kcauto.bin --cfg <your_config_name>` to specify your own config file  
      (note that you do not need to add `.json` here)

### Developer
_Your own Python environment, free to edit/fix the tool yourself._

* Install Python 3.7.3
* (Unix only) Install additional pacakges `python3-tk scrot`
* Install pip if not already installed
* (Optional, but recommended) Install `pipenv` using `pip install pipenv`
* Install dependencies:
  * `pip`-mode: `pip install -r requirements.txt`
  * `pipenv`-mode: `pipenv shell`, then `pipenv install --ignore-pipfile`

* Windows
    * run `python .\kcauto\kcauto_cui.py`
    * or, run `python kcauto --cfg <your_config_name>` to specify your own config file  
      (note that you do not need to add `.json` here)
* Linux
    * Run `python3.7 ./kcauto/kcauto_cui.py`
    * or, run `python3.7 kcauto --cfg <your_config_name>` to specify your own config file  
      (note that you do not need to add `.json` here)