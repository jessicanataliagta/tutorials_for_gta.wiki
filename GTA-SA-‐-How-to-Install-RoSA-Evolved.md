 # **Very important:**
- Rename your game folder to "Grand Theft Auto San Andreas - Modded" to avoid Steam or Rockstar Launcher resetting the game files.  
![image](https://github.com/user-attachments/assets/57ee7175-345f-45ec-a9f0-208ee23542c9)  

- You need to make sure you have the version 1.0 of the game. If your game version is from Steam or Rockstar Games Launcher, then you need to downgrade the game. You can downgrade with [this](https://github.com/jessicanataliagta/tutorials_for_gta/wiki/GTA-SA-‐-How-to-downgrade-your-game-to-version-1.0) or [this](https://www.mixmods.com.br/2021/09/primeiros-passos-para-montar-um-gta-modificado/#Downgrade).  

- The mod works on SAMP, more info at bottom of the page. It's not possible to use the mod on MTA. 

- If you get a error on "ImgLimitAdjuster.asi", that's because you are running the wrong executable file from the game. You need to run "gta_sa.exe" that comes in the essentials pack.  

- If even with a proper installation you get crashes, there's probably something wrong in your modloader cache folder. Press the key Windows  R and write this: %localappdata%/modloader   
Then press enter and delete the folders inside the that modloader folder.  

- If your game keeps crashing no matter what you do. You can try to install the mod in a clean/fresh install of the game. 

***

# INSTALLING ROSA EVOLVED INTO YOUR GAME
1-Download the [Essentials pack](https://www.mixmods.com.br/2019/06/sa-essentials-pack/) and extract into your game's root folder, replace files when asked.  
![image](https://github.com/user-attachments/assets/54330ff0-056f-401d-af96-073912bda610)  
Note: [The ImgLimitAdjuster.asi error](https://i.imgur.com/dip6vgw.png) is caused by not using the gta_sa.exe that comes with the essentials pack.  

2-Download [MixSets](https://www.mixmods.com.br/2022/03/sa-mixsets/) (password: mixmods.com.br) and extract to ModLoader folder. Your AV might block the file, but don't worry, MixSets was made by MixMods owner, its [open source](https://github.com/JuniorDjjr/SA-MixSets) and safe to use. If you still don't trust, you can set "MemoryAvailable = 1024" on [Open Limit Adjuster](https://www.mixmods.com.br/2022/10/open-limit-adjuster/) or use [Improved Streaming](https://www.mixmods.com.br/2022/04/improved-streaming/) with the .ini made for RoSA (on the settings folder).  
![image](https://github.com/user-attachments/assets/e89d603b-7e2d-4762-b848-3e70064932e2)  

3-Open MixSets.ini with windows notepad, search for "StreamMemory" and set as "1024" and optionally you can search for "Anisotropic" and set as 8 or 16.      
![image](https://github.com/user-attachments/assets/9f7a2342-02d4-460a-bce9-64467b819e99)  

4- Extract RoSA Evolved folders to ModLoader folder.  
![image](https://github.com/user-attachments/assets/65f4f63a-db23-419d-9e63-ee8b3042b27d)  

# **Now RoSA Evolved is installed in your game, enjoy!**
![image](https://github.com/user-attachments/assets/86ce4fec-dd6b-4f49-9a29-e28b0e788d76)
If your game crashes or have other issues, you certainly made a mistake (like forgetting to increase the game memory on mixsets etc), Go back and do the process again with more attention or go on mixmods discord to get support.  

# **How to use RoSA Project Evolved with Proper Fixes mod** 
To use RoSA and [Proper Fixes](https://www.mixmods.com.br/2025/01/sa-proper-fixes/) you need to download Proper Fixes version made for RoSA.
You also need to go to modloader.ini in your modloader folder, open it with windows notepad and put the line:  
Proper Fixes = 60  
![image](https://github.com/user-attachments/assets/2eb7b7da-35d3-4310-96af-68a6e6f90a24)   
You can learn more about modloader priority [here](https://www.mixmods.com.br/2015/07/tutorial-dicas-tudo-sobre-modloader-gta/#Priority).  


# **How to use RoSA Project Evolved in Samp**  
Since the 15 july 2025 version of the mod, the SAMP necessary files are already available inside the mod. You only need to download [ModdedSAA](https://www.mixmods.com.br/2020/01/moddedsaa-carregar-arquivos-bloqueados-no-samp/#) and the mod will work. (For public release version, get the files [here](https://www.mediafire.com/file/nukrrklxt7vgozg/SAMP_CONFIG_FILES.7z/file))  
[Here](https://i.imgur.com/IGrx0Pv.jpeg) you can see a image of the mod running on SAMP.  

# **OPTIONAL BUT RECOMMENDED MODS:**
* [Skygfx Extended](https://www.mixmods.com.br/2024/03/sa-skygfx/)  | [Atmosphere Interface Pack](https://www.mixmods.com.br/2021/01/atmosphere-interface-pack-interface-hd/)  | [Mobile Font Fixed](https://www.mixmods.com.br/2019/12/mobile-font-fixed-fonte-do-gta-sa-mobile-corrigida/)   | [Loadscreens 4K Definitive](https://www.mixmods.com.br/2021/12/loadscreens-4k-definitive-artworks-widescreen-hd/)   | [GTA SA HD Movies Folder](https://www.mixmods.com.br/2020/11/gta-sa-hd-movies-folder-intro-em-hd/)   | [Project2DFX](https://www.mixmods.com.br/2020/02/sa-project2dfx/)  | [Improved Streaming](https://www.mixmods.com.br/2022/04/improved-streaming/)  | [Graphics Tweaker](https://www.mixmods.com.br/2022/09/graphicstweaker/)
* [Proper Fixes](https://www.mixmods.com.br/2025/01/sa-proper-fixes/)  
**Note that you need to download the version "Proper Fixes - for RoSA Evolved" and that the ModLoader priority number for Proper Fixes must be higher than RoSA, otherwise your game will crash.**   




