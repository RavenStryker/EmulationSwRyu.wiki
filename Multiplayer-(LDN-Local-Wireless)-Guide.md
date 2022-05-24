# Multiplayer: Local Play/Local Wireless Guide

## Ryujinx now offers multiplayer support over the internet via LDN/Local Wireless emulation in a special preview build. LDN2.4 has been released, offering LAN Mode connectivity with Switch consoles!
## Get it here!
### Windows: https://www.patreon.com/file?h=45268370&i=9248983
### Linux: https://www.patreon.com/file?h=45268370&i=9248979

## Table of Contents

[LDN/Local Wireless](#ldn)

[LAN Mode](#lan-mode) 
 
[LAN Mode Game List & Cheat Sheet](#lan-mode-games-cheat-sheet)  

LDN
===

This feature emulates the "Local Play" or "Local Wireless" multiplayer mode in a particular game, but connects you with other Ryujinx players anywhere in the world with internet access. 
Give these games a try and let us know how they work!  
For Animal Crossing: New Horizons, if you previously downloaded the Patreon save file and still have the default player name and town name, you will need to change them in order to use the multiplayer connection. Click [here](https://github.com/Ryujinx/Ryujinx/wiki/How-to-Change-Your-Player-Name-and-Town-Name-with-Animal-Crossing:-New-Horizons-Renamer) for an easy guide!

Note: this feature does _**not**_ work with "Online Mode" which uses the Nintendo Switch Online service. 

### Requirements:
- an active high-speed internet connection.
- the Ryujinx application must be enabled for inbound traffic in your firewall if you are the game host. Windows Firewall, if enabled, will pop-up prompting you to allow access. Make sure to click the button to allow it!
- UPNP enabled in your router/firewall for P2P mode (most routers already have this enabled). Otherwise the game can still work (albeit with higher latency) using the proxy host.
- the same game version as those you are playing with e.g. Animal Crossing: New Horizons 1.4.2; mixing game versions will _**not**_ work!

### Configuration Options:

Multiplayer support via P2P network hosting is already enabled by default in this preview build. In most setups, it will simply work without any configuration.

**Specific Options:**

_**Mode:**_  
Set to _Ryujinx Ldn_ by default. Change the dropdown to Disabled if you wish to disable the multiplayer functionality.

_**Disable P2P Network Hosting:**_  
Unchecked by default. If you are experiencing connectivity issues and cannot get P2P to work, you may check the box labeled "Disable P2P Network Hosting (may increase latency)" to instead use the Ryujinx proxy host server.

_**Username:**_  
**This option is no longer in this menu.** Instead, we now have user profiles; create a profile and choose your username in **Options > Manage User Profiles**.

_**Network Passphrase:**_  
Empty by default. In this state, you will be able to connect to anyone else playing the same game version as yourself. We do recommend changing this to something unique, by either creating a passphrase yourself or clicking the "Generate Random" button and sharing it with your friends to enter the same passphrase. This will protect unwanted parties from joining your game, as well as limit the number of potential rooms to join for popular games like Animal Crossing: New Horizons. We want to make sure you get to the right island!

![image](https://user-images.githubusercontent.com/62343878/91091163-6f0b4c80-e613-11ea-8dc6-fe44a30cb4e0.png)

LAN Mode
========

LAN Mode, or LAN Play, allows you to connect with a Switch console on the same network as your PC running Ryujinx, as long as the game supports it as well. See below for a list of games with a LAN mode. Be sure to select "Default" in the dropdown, unless you are aware of the need for a different option!  
![image](https://user-images.githubusercontent.com/62343878/106516185-eaf7a380-6493-11eb-9625-def43e8ad31a.png)  

LAN Mode Games
=======================================
[ARMS](#arms)  
[Bayonetta 2](#bayonetta-2)  
[Mario & Sonic at the Olympic Games Tokyo 2020](#mario-and-sonic-at-the-olympic-games-tokyo-2020)    
[Mario Kart 8 Deluxe](#mario-kart-8-deluxe)  
[Mario Tennis Aces](#mario-tennis-aces)  
[Pokkén Tournament DX](#pokkén-tournament-dx)  
[Pokémon Sword and Pokémon Shield](#pokémon-sword-and-pokémon-shield)  
[Saints Row: the Third - The Full Package](#saints-row-the-third-the-full-package)  
[Splatoon 2](#splatoon-2)  
[Titan Quest](#titan-quest)

ARMS  
====
Press Press `Left Analog stick button (hold down)` and press `L` + `R` on the main menu screen. The "Local" option will change to "LAN Play".  

![2021-02-01 14_14_47-Ryujinx 1 0 0-ldn2 1 - ARMS v5 4 0 (01009B500007C000) (64-bit)](https://user-images.githubusercontent.com/62343878/106519052-f3ea7400-6497-11eb-84e1-fd2f086c8e33.png)

Bayonetta 2  
===========  
Enter tag climax and highlight local play. Press `Left Analog stick button (hold down)` and press `L` + `R`.  

![image](https://user-images.githubusercontent.com/62343878/106519536-ac181c80-6498-11eb-87bc-260d9da6be75.png)

Mario and Sonic at the Olympic Games Tokyo 2020
===========================================  
Press `L` + `R` + `Left Analog Stick Button` on the main menu screen. The "Local Play" option will change to "LAN Play".  

![image](https://user-images.githubusercontent.com/62343878/106519747-01ecc480-6499-11eb-83b4-5b7487e00baf.png)

Mario Kart 8 Deluxe
===================
Press `L` + `R` + `Left Analog Stick Button` on the main menu screen. The "Wireless Play" option will change to "LAN Play".  

![image](https://user-images.githubusercontent.com/62343878/106518403-1203a480-6497-11eb-8f9d-99063198d6ed.png)

Mario Tennis Aces
=================
Select Free Play from the Main Menu. Press `Left Analog stick button (hold down)` and press `L` + `R`. The "Local Play" option will change to "LAN Play".  

![image](https://user-images.githubusercontent.com/62343878/106520124-84758400-6499-11eb-8790-7001fc63eee5.png)

Pokkén Tournament DX  
====================  
You must use game version 1.3.3 or newer. From the main screen select a game. Press `B` + `X` + `Dpad-Down` and press `L` + `R`. A new screen asking if you want to enter Event Mode will appear.  

![image](https://user-images.githubusercontent.com/62343878/106525027-9870b400-64a0-11eb-9625-d65a5383b3ae.png)

Pokémon Sword and Pokémon Shield
==================== 
Press `L` + `R` + `Left Analog` in the options menu. The following screen/prompt will pop up. NOTE: you must have gotten far enough in the game to  unlock multiplayer in order to use LAN Mode!  

![image](https://user-images.githubusercontent.com/62343878/106521445-7c1e4880-649b-11eb-91b5-4cb25b343fa6.png)

SAINTS ROW THE THIRD THE FULL PACKAGE
=====================================  
At the main menu, select "CO-OP CAMPAIGN" and then Select "LAN GAME".  

![image](https://user-images.githubusercontent.com/62343878/106521866-1e3e3080-649c-11eb-9f79-6cbb3e9b4245.png)

Splatoon 2
==========  
Press `L` + `R` + `Left Analog` at the local play option. Hold down for 4-5 seconds until the LAN mode is activated. You will see the following prompt:  

![image](https://user-images.githubusercontent.com/62343878/106522652-44180500-649d-11eb-994c-081e851b08ff.png)

Titan Quest
===========  
This game has graphical issues and is not recommended to play in LAN Mode.

