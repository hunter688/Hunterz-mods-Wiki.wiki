## AI BANDITS INSTALATION
This guide will explain how to install AI Bandits on your server using server panel provided by your host. 
In this guide we assume that you have already installed required mods to run DayZ server such as CommunityFramework (CF) and any type of admin tools.   
**AI Bandits mod does not have any** other **dependencies for core functionality**, only those two mods. **Alternatively you can install DayZ-Dog mod for more features**

Log into your administration and click on the Workshop button to open STEAM Workshop for DayZ game.
Type AI Bandits in the search field and press enter to show search results   
Now find AI Bandits mod made by HunterZ and press the install button and wait for the installation to finish

![admin_inst](https://github.com/user-attachments/assets/5998ffac-058a-414e-9737-5cbe3604f488)

Make sure your command line has the new mod added, the mod part of your .bat file/command prompt should look something like this   
´´"-mod=@CF;@Community-Online-Tools"´´
**Now you can fire up your server and let the mod create configuration json file.**   
This files location will vary depending on your server hosting provider. 
The most common locations are in a folder called either config, instance or profile in the root of your server.
In this folder you will find a subfolder named "AI_Bandits" and inside this a default configuration file **DynamicAIB.json** for patrols and guards, **StaticAIB.json** for static NPC 

**Now stop the server again** and go to @AI Bandits/Doc folder where you can find a few additional example configs for various maps like Livonia, Chernarus, Namalsk, Bitterroot and so on, feel free to copy the json file for your map to AI_Bandits subfolder in your config, profile or instance folder and tweak it to your liking. After you are done tweaking the file, rename it to **DynamicAIB.json**   
If you do not find a config for your map, it means that the map is not used that much and you have to edit the default config yourself.

## A Big thank you to [Scalespeeder Gaming](https://www.youtube.com/@ScalespeederGaming) for his how-to video   
[<img width="621" height="358" alt="image" src="https://github.com/user-attachments/assets/1741ab2a-9f0f-4ada-bdbb-73d2768dc143" />](https://youtu.be/jRzCd2U2Vus?si=OxLtEvi9jQGhuMjP)