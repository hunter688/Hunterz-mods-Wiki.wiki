![qustionmarkjson](https://github.com/user-attachments/assets/1e19101e-6625-4520-8c9f-150d87b5aabb)

### TERM EXPLANATION
**ARRAY** - array is an ordered list of values, it can be easily recognized by being enclosed in square brackets []. 
Elements inside array are separated by commas. Content of the array can hold mixed data types like strings, numbers, objects, or other arrays.

**INTEGER** - Numeric data type, for example `"accuracy": 75.0,`

**STRING** - Simple text representing structured data, for example `"name": "Petrovka_West",`

**SWITCH/BOOLEAN** - Simple numeric switch to turn features on or off, 1=true (on), 0=false (off), example `"crashsites": 1,` 
 

***


### `"version":`
**Integer**   
This line represents
 the current version of the mod, **never change this on your own**

### `"showtriggers":`
**Switch**   
Switch to turn the visibility of sniper triggers on or off

### `"crashsites":`
**Switch**   
Switch to turn the NPCs by helicrash sites on or off

### `"GroupLocations":`
**Array**   
An array of patrols you have created, this block contains every single group of NPCs with all its properties like coordinates, names, clothes and so on

### `"name":`
**String**   
The name of the group, this name has 2 functions. First is just informative for you to know where the NPC group actually is. The other purpose is to spawn this NPC group using triggers with SpawnerBubaku mod. But about that we talk later.
example:   

`"name": "Balota",`

### `"faction":`
**String**   
Tells the game which faction is the group part of. Values Bandits or Guards.

### `"waypoints":`   
**Array**   
This part is an array of coordinates that determine the NPC group planed route from point A to point B.   
You can learn how to get these coordinated for routes in [this video](https://www.youtube.com/watch?v=DEYRPOQfRU4)

### `"npcclasses":`
**Array**   
This is a array for the NPC class names. In DayZ, each survivor has its own name, the list of these names can be found [here](https://dayz.fandom.com/wiki/Survivors#Available_Survivor_Models).  
Bandit AI NPC class names consist of 2 parts, first is prefix telling the game that the NPC is from Bandit AI mod, the prefix is "BanditAI_". The second part is the actual name of the survivor model you can find in the link above.  
Lets take model named Irena. By adding the **BanditAI_** prefix you will tell the game that you want a Bandit AI npc with Irenas face, the final NPC class will be **BanditAI_Irena**

`"npcclasses": ["BanditAI_Irena"],`

### `"weaponpool":`
**Array**   
This part is for defining weapons and weapon sets. You can use predefined presets, single weapon or multiple weapons

### `"accuracy":`
**Integer**   
Defines the accuracy of NPCs, values are from 0 to 100, the higher the value, the more accurate NPCs are

### `"dog":`
**Integer**   
Numbers representing types of dogs like Dobermann, Rottweiler, German Shepperd and so on. You have to install DayZ-Dog mod to use this feature. Values 1 to enable, 0 to disable.

### `"npcproperties":`
This block contains AI Bandits properties such ass clothing slots (head, mask, body, vest and so on) as well as loot definition

### `"PredefinedWeapons":`
**Array**   
This part is for building weapon presets, it contains weapons class names as well as classname weapon attachments like optics, butstocks, hanguards, magazines, ghillie wraps and so on and it always needs to have the Predefined_ prefix

***
