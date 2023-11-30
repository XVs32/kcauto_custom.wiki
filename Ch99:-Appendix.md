## Make your own event map support

*The author takes too long to update event support?*  
*How about making your own event update pack?*  

**Warning:** If you don't have your own kcauto python environment, then it is highly impossible for you to make your own update pack(since you have no access to `kcauto/kca_enums/nodes.py`)

There are three things to setup:
1. assets (`assets/combat/_event_next_page_<X>.png` and `assets/combat/_event_world_E-<X>.png`)
2. map data (`data/combat/E-<X>.json`)
3. nodes (`kcauto/kca_enums/nodes.py`)

---

### Assets
For assets, you have to capture ref of the map icon  
FROM  
![image](https://github.com/XVs32/kcauto_custom/assets/16824564/9d93d251-8838-45ac-89dd-40c5bc804bd0)  
TO  
![_event_world_E-1](https://github.com/XVs32/kcauto_custom/assets/16824564/d3f65230-0625-4e6b-9d24-6f90ed9c7b98)  

And the next page button  
FROM  
```
LOL, can't find the original pic at the moment
It's the big red triangle next page button on the right
```
TO  
![_event_next_page_1](https://github.com/XVs32/kcauto_custom/assets/16824564/cf5b74fb-4279-4dea-b7d1-76872cc3871e)

Then replace the files in `assets/combat/_event_next_page_<X>.png` and `assets/combat/_event_world_E-<X>.png`

---

### map data

Map data defines the node, edge, and enemy type in a map.
Let's take a look in `E5.json`

``` = json
{
    "world": "E",               //This is an event map
    "subworld": 5,              //The 5th world
    "panel": 1,                 //It is located at the 1st panel (The upper one), this is needed because for example E1~E3 could all located at page 1
    "page": 3,                  //It is located at 3rd page
    "enemy_context": [          //What type of enemy will appear in this map, these data will then provide to quest module
        "subs",
        "carriers",
        "transports"
    ],
    "nodes": {                  //Coords for every nodes, this is the offset from top left of the GAME WINDOW(not your browser or screen) to the node
        "A": {
            "coords": [
                157,
                273
            ]
        },
        ...
        ...
        "L2": {
            "coords": [
                775,
                424
            ]
        }
    },
    "edges": {                   //The edge between every nodes, this is defined in the api from kancolle
        "1": [
            "Start 1",
            "A"
        ],
        ...
        ...
        "37": [
            "V",
            "U"
        ]
    }
}
```

#### For the coords:   
From [issue#20](https://github.com/XVs32/kcauto_custom/issues/20) and [discussion#71](https://github.com/XVs32/kcauto_custom/discussions/71#discussioncomment-7713804):  
"As far as I know there is no website that provide the X/Y coordinate for the nodes.
Personally I made a tool in `./tool/get_mouse_location.py`

You click top left (red circle) of the map, then click from A to Z (yellow circle), it will shows you the X/Y coordinate then you can copy(and edit) the result."

![top_left](https://github.com/XVs32/kcauto_custom/assets/16824564/4f2b89b1-4d2e-4d7c-88b8-0ea7dcac6dc0)


#### For the edges:  
You can find them from [KC3 source code](https://github.com/KC3Kai/KC3Kai/blob/master/src/data/edges.json)

---

## Nodes

This file contains all nodes that could possibly appear in any map.  
It has most of the nodes, but every event there are always new nodes.  
Like, seriously, what the X is `ZZ2` LOL...

Just add any new node into both `NodeEnum` and `NamedNodeEnum`

```
class NodeEnum(EnumBase):
    N1, N2, N3, N4, N5, N6, N7, N8, N9, N10 = 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    NA, NB, NC, ND, NE, NF, NG, NH = 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'
    ...
    ...
    NZ7, NZ8, NZ9, NZZ, NZZ1, NZZ2 = 'Z7', 'Z8', 'Z9', 'ZZ', 'ZZ1', 'ZZ2'
    NZZ3 = 'ZZ3'

    ...
    ...

class NamedNodeEnum(EnumBase):
    N1, N2, N3, N4, N5, N6, N7, N8, N9, N10 = 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    NA, NB, NC, ND, NE, NF, NG, NH = 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'
    NI, NJ, NK, NL, NM, NN, NO, NP = 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P'
    NQ, NR, NS, NT, NU, NV, NW, NX = 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X'
    NY, NZ = 'Y', 'Z'
    ...
    ...
    NZ7, NZ8, NZ9, NZZ, NZZ1, NZZ2 = 'Z7', 'Z8', 'Z9', 'ZZ', 'ZZ1', 'ZZ2'
    NZZ3 = 'ZZ3'
```




