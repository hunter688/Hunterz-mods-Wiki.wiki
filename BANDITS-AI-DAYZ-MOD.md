![BanditsAI_wiki](https://github.com/user-attachments/assets/63e560c5-7fc9-481c-8f9c-7e89aceca121)

## WHAT THIS MOD DOES
This mod adds AI NPCs which are based on Infected simulation rather than player simulation used by other AI mods. 
It is completely different than any other AI mod. The **biggest benefit of infected simulation is very low server resources consumption** compared to player based AI.
So this mod is aiming at server owners who want simple leightweight and fun AI mod without various dependencies.

Using Infected simulation however has its drawbacks and limitations. 
On the other hand you can save a lot of server resources by bypassing 
redundant features present in player simulation, that not everyone finds appealing or usefull.

**IMPORTANT NOTE:**
Installation and configuration of this mod requires basic knowledge of DayZ server architecture and basic knowledge of JavaScript Object Notation (JSON) files as well as eXtensible Markup Language (XML) files.

 **This mod, due to its complexity, is NOT recomended for new server owners who never ran a DayZ server before**

***

## BANDITS AI INSTALATION
This guide will explain how to install BanditsAI on your server using server panel provided by your host. 
In this guide we assume that you have already installed required mods to run DayZ server such as CommunityFramework (CF) and any type of admin tools.

Log into your administration and click on the Workshop button to open Workshop for DayZ game.
Type AI Bandits in the search field and press enter to show search results
Find AI Bandits mod made by HunterZ and press the install button

![admin_inst](https://github.com/user-attachments/assets/5998ffac-058a-414e-9737-5cbe3604f488)

**Now you can fire up your server and let the mod create configuration json file.**   
This files location will vary depending on your server hosting provider. 
The most common locations are in a folder called either config, instance or profile in the root of your server.
In this folder you will find a subfolder named "AI_Bandits" and inside this a default configuration file **DynamicAIB.json** for patrols and guards, **StaticAIB.json** for static NPC and few additional example configs for various maps like Livonia, Chernarus, Chiemsee and so on 

### BANDITS AI CONFIGURATION
* [JSON BREAKDOWN](https://github.com/hunter688/Hunterz-mods-Wiki/wiki/Bandits-AI-json-breakdown)