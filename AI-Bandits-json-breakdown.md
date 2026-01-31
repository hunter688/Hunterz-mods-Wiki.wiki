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
Debug function for admins only, its a switch to turn the visibility of sniper triggers on or off. Always set this to 0 after you are done debuging

### `"crashsites":`
**Switch**   
Switch to turn the NPCs by helicrash sites on or off

### `"cardamage":`
**Switch**   
Switch to turn car and its crew damage on and off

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
Tells the game which faction is the group part of. Values **Bandits** or **Guards**. There is difference between Guards and Bandits.  
**Bandits do not attack zombies** and are not attacked by zombies. **Guards do attack zombies** and are attacked by zombies

### `"waypoints":`   
**Array**   
This part is an array of coordinates that determine the NPC group planed route from point A to point B.   

### `"npcclasses":`
**Array**   
This is a array for the NPC class names. In DayZ, each survivor has its own name, the list of these names can be found [here](https://github.com/hunter688/Hunterz-mods-Wiki/wiki/AI-BANDITS-CLASSES). The only exception is Mirek, **Mirek does NOT exist** in AI Bandits, he was **renamed to Adam**. 
Bandit AI NPC class names consist of 2 parts, first is prefix telling the game that the NPC is from Bandit AI mod, the prefix is "BanditAI_". The second part is the actual name of the survivor model you can find in the link above.  
Lets take model named Irena. By adding the **BanditAI_** prefix you will tell the game that you want a Bandit AI npc with Irenas face, the final NPC class will be **BanditAI_Irena.**
The amount of class names always equals the amount of NPCs in the patrol

`"npcclasses": ["BanditAI_Irena"],`

### `"weaponpool":`
**Array**   
This part is for defining weapons and weapon sets. You can use predefined presets, single weapon or multiple weapons and even mixed, Example:     

**Single weapon**  
`"weaponpool": ["Hatchet","SplittingAxe","CombatKnife"],`   
**preset**  
`"weaponpool": ["Predefined_AKM"],`  
**or mixed**  
`"weaponpool": ["Predefined_AKM","CombatKnife","Hatchet"],`  

**If you use the first method** without "predefined_" prefix, all **weapons will be WITHOUT attachments**, this is a good way to use melee weapons like baseball bats, axes, knifes and so on. **Weapons are picked RANDOMLY**, if you want something to have higher chance to be drawn you have to repeat it several times like this:   
`"weaponpool": ["Hatchet","Hatchet","Hatchet","Hatchet","CombatKnife"],` with this Hatchet has a chance of 1:4 that it will be used instead of combat knife, the more times you repeat this, the higher the chance. If you want a **100% chance**, use only **one specific item**.

### `"accuracy":`
**Integer**   
Defines the accuracy of NPCs, values are from 0 to 100, the higher the value, the more accurate NPCs are. AI Bandits cannot "use" things per-se, so **whether there is an optics** or flashlight on the weapon **doesnt matter**, it has no impact on the accuracy. Shooting is build upon technology called raycast which assures that AI will shoot only what it actually sees. Imagine it like sun rays but for eyes, if there is nothing, the rays go throught, if there is something in the way the rays cant go through and it casts a shadow. Raycast works same way

### `"grenadechance":`  
**Integer**   
Defines the procentual chance for the NPC or patrol to throw the grenades, value 1-100 (-1 to disable completely)

### `"dog":`
**Integer**   
Numbers representing types of dogs like Dobermann, Rottweiler, German Shepperd and so on. You have to install DayZ-Dog mod to use this feature. Values 1 to 35 for dog type or 0 to disable dog completely. Only the group leader who is randomly picked from the NPC pool does have a dog, so there is **one dog per group**. List of DayZ-Dog dogs can be found [here](https://github.com/hunter688/Hunterz-mods-Wiki/wiki/DAYZ%E2%80%90DOG-CLASSES)

### `"npcproperties":`   
**Object**  
This block contains AI Bandits properties such as clothing slots (head, mask, body, vest and so on) as well as loot definition   
If a mask (any, even balaclava) is present in Mask slot, the dog (if present) will autoequip dog gas mask

### `"SniperLocations":`
**Array**   
This block is for your snipers, different style of NPCs who are using triggers to focus on a certain location to shoot upon whatever enters the trigger area. This block's structure is exactly the same as for patrols, except for 3 additional values. These are sniper specific additional data.

### `"positions":`
**Array**   
This is an array that defines the positions snipers will spawn on, you can use either one fixed possition for the sniper to spawn at all times or you can use multiple coordinates to spawn the sniper randomly on any of these coordinates.

### `"fixedpos":`
**Switch**  
Should the sniper NPC try to be in the place at all times without moving? This is experimental feature and may or may not work, values are 1=true (yes), 0=false (no)

### `"triggerpos":`
Coordinates for the sniper trigger, its size is fixed, but possition can be altered. You can enable vizual representation of the triggers by setting `"showtriggers":` value to 1

### `"PredefinedWeapons":`
**Array**   
This part is for building weapon presets, it contains weapons class names as well as classnames of the weapon attachments like optics, butstocks, hanguards, magazines, ghillie wraps and so on and it always needs to have the Predefined_ prefix.   

`"name": "Predefined_AKM",` - This is the name of the preset, you can name it however you want   
`"weapon": "AKM",` - The actual class name of the gun, class names can be found in types   
`"attachments": ["Mag_AKM_30Rnd","AK_WoodHndgrd","AK_WoodBttstck"]` - List of attachments that can be used on the weapon

***

## !!! ALWAYS USE [VALIDATOR](https://jsonlint.com/) AFTER YOU TWEAK JSON FILES !!!
