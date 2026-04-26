# WHAT THIS MOD DOES

SpawnerBubaku is a **server side** (does not require to be downloaded by client) **mod**. It is a spawner. Spawner is a mod that can spawn item or entity on coordinates under certain conditions defined in json configuration file. It is intended to replace DayZ default types and territory spawning system on places where it no longer works, does not work as it should or conditioned spawning is required.   
It was originaly designed for the server **Living off the Land Namalsk | PvE** to spawn entities in places such as bunkers and underground areas either already present in maps like Namalsk, or areas created in DayZ editor. This mod is using mechanism called **trigger**.   

<img width="750" height="375" alt="image" src="https://github.com/user-attachments/assets/5e13b771-56f8-4856-ab18-6ec84bd69d26" />   



**Trigger** is an "area" so to speak, which when crossed or entered, **will spawn predefined thing or entity on predefined coordinates**. This system can be used to spawn various entities (zombies, custom creatures and so on), gear or newly AI Bandits on various places as you progress through a bunker, dungeon or any kind of moded area. Triggers can have various forms, it can be a cylinder shape, rectangle shape, square shape a line or a point. Using this system also spares server resources as these things or entities spawn only under certain conditions as you cross the trigger.   

**As of March 2026 SpawnerBubaku also includes another spawner previously known as SharkSpawner or SimpleSpawner. This spawner allows server owners to spawn various entities and items on exact coordinates without the need for triggers. It was intended for use with mods like DayZ Shark since DayZ Shark does not have territories and has to be spawned in water manualy. This spawner has its own config file named StaticBubakuSpawner.json**

As mentioned above, this is a serverside mod, this means you have to set it up as such. Instead of adding it to your command line the usual way, you have to add it like this 
### `-servermod=@SpawnerBubaku`

***
### ADD-ONS   
[**SPAWNER BUBAKU DOORS by Buddy**](https://steamcommunity.com/sharedfiles/filedetails/?id=3676586330)    
Buddy created doors with timing to give your Editor areas time to initialize. It will allow you to set a time interval before the doors actually start to open