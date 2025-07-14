## Prerequisites: 
- A Nintendo Switch 1 console
- A physical or digital copy of The Legend of Zelda: Breath of the Wild v1.6.0 and it DLCs (required for most mods including Second Wind)
- A 64-bit computer capable of reading/writing on a micro SD card running Windows (ideally) or Linux with at least 20GB of free space
- A micro SD card with at least 20GB of free space

## Modding your console:

First things first, if you want to play with mods or play on emulator in order to play with mods, you **need an hacked console**. Note that modding your console will not restrict any of it usage, and will in fact open new ones with mods, custom themes etc.  
If your console is already modded feel free to head to the next section of this guide.

Not all Switch can be soft-modded (through an exploit) but all can be modded using a modchip. For more informations about modding your Switch we recommend to follow [this guide](https://switch.hacks.guide/).

## Dumping the game:

In order to install Second Wind and eventually play on emulator you will have to dump your copy of The Legend of Zelda: Breath of the Wild and transfer it to your PC (yes, even if you want to play directly on console). Note that the full dump is about 15GB, so make sure to have at least 20GB free on both your micro SD card and PC.  
The first step is to make sure that you're using game version `1.6.0` (note: `1.8.0` and above were recently released by Nintendo to increase compatibility with the Switch 2 alongside bug fixes. The changes seem to be pretty substantial and mods do not work on those versions as of now) and that DLCs are correctly installed. If it's the case when launching BotW it should say `ver. 1.6.0` and `DLC ver. 3.0` at the bottom right of the title screen.  

![title-screen](https://github.com/user-attachments/assets/3ca2a0e2-4db2-458a-a6fc-b7e12c29ba2f)

There are 2 ways to dump the game, both being detailed on [this page](https://dardel.codeberg.page/nxdumpguide/).  
If you want to play on console I would recommend to use the `Dumping RomFS (Modders)` method, but if you want to play on emulator you can follow `Dumping to PC (Emulator users)` and extract the RomFS (required for installing the mod) from the ROM using the emulator.  

Note: instructions to extract RomFS from your ROM are included at the end of the next section since you first need to set up the emulator.

Once you have dumped your game and DLC in romfs format I suggest to put them in a folder you can easily access, like `C:/Games/Switch/Breath of The Wild/Game+Update/romfs` and `C:/Games/Switch/Breath of The Wild/DLC/romfs`. You can safely delete your dump from the micro SD card after you have transferred it to your PC.

## Optional - Installing Ryubing:

Ryubing, a Nintendo Switch 1 emulator, is a continuation project to the now discontinued Ryujinx. You can find a guide to set up the emulator including download links on [this page](https://git.ryujinx.app/ryubing/ryujinx/-/wikis/Setup-&-Configuration-Guide).  
If you want to play at higher resolution and framerate we recommend the [NX-Optimizer](https://www.nxoptimizer.com/games/breath-of-the-wild/) by MaxLastBreath, which you can also use on console if you want to.  

In order to dump your game first make sure that the game, update and DLCs are properly setup in the emulator, if that's the case when you launch the game it should say `ver. 1.6.0` and `DLC ver. 3.0` at the bottom right of the title screen just like when you dumped it.  
First, to dump the Game and Update right click on BotW on Ryu's main menu, head to `Extract Data > RomFS`, you will be prompted to select a folder to dump the RomFS into, I suggest to use `C:/Games/Switch/Breath of The Wild/Game+Update/romfs` (select the `romfs` folder), after a few seconds (or minutes) the operation will complete.  

![Ryu-1](https://github.com/user-attachments/assets/df150629-d036-4aef-9fef-8234731bd9a4)

Now to dump the DLC you will have to follow the same operation: right click on BotW, `Extract Data > DLC RomFS`.  

![Ryu-2](https://github.com/user-attachments/assets/bede96f8-90af-4bb7-afc7-f525ef059ccb)

This time you will get asked DLC you want to dump, you only need the first one `01007EF00011F001`, select it and press `Continue`, you will be asked what folder you want to dump to, do NOT dump to the folder with your Game+Update romfs and instead create a new `romfs` folder, I suggest to use `C:/Games/Switch/Breath of The Wild/DLC/romfs`.  

![Ryu-3](https://github.com/user-attachments/assets/23de6f28-42e6-4cf9-9a3f-8dab7be8789a)

## Setting up BCML:

We are aware that UKMM has been around for quite a while now, but due to issues on both the mod and ukmm's side the Switch build doesn't currently work with it. This guide will be updated if the situation evolves.

First, bcml has 2 requirements, the first one being [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) that you can download by clicking on this direct link. To install it simply run the exe and wait for the setup to complete.  
The second requirement for bcml is [Python 3.8.10](https://www.python.org/downloads/release/python-3810/), if you are a Windows user you can download the Installer by clicking [here](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe). When launching the installer, before clicking the `Install Now` button make sure to tick `Add Python 3.8 to PATH` at the bottom of the window.

![python-setup](https://github.com/user-attachments/assets/824256eb-b7c8-4b77-95c3-d030883395c4)

For Linux user please refer to your distribution's documentation.  

Once you have installed `Visual C++ Redistributable` and `Python 3.8.10` you can open a command prompt (to do so use the `Windows+R` shortcut and type in `cmd`) and copy and paste the following command: `pip install bcml==3.10.4`. BCML's latest version is technically `3.10.8`, but it only benefit is to support `Python 3.9` (which we don't need) and has the drawback of not supporting some old mods using the `BNP v2` format (you will get a `Definition` error), for those reasons we recommend to use `3.10.4`, even if `Second Wind` works fine on the latest BCML version.  
Once the installation is completed simply use the command `bcml` to open it. You can create Desktop and Start Menu shortcuts in the `Settings` tab for convenience.  
Note: if you get a `SyntaxError` when typing `pip install bcml==3.10.4` you're in the Python console, which is not what we want, refer to the instructions above on how to correctly open the Windows console.

After a few clicks, you will reach the `Settings` Tab, the first thing you want to do is tick `Use Switch Mode` at the bottom right.

![Settings-1](https://github.com/user-attachments/assets/f1001f4d-16cb-4538-8758-0bb28081f628)
![Settings-2](https://github.com/user-attachments/assets/a1660c22-40f7-4e4c-8814-5efae9fa293d)

For the `Game Folders` category:  
You can safely ignore the `Cemu Directory` and `Update Directory` on the left as those are for the Wii U version of the game.  
On the right, the `Base+Update Directory` must point to the `romfs` folder containing your Base+Update dump, if you have used the directories suggested earlier in this guide set it to `C:/Games/Switch/Breath of The Wild/Game+Update/romfs`. Same story for the `DLC Directory`, set it to the `romfs` folder containing your DLC dump, when using the directories suggested earlier set it to `C:/Games/Switch/Breath of The Wild/DLC/romfs`.  
If the directories are properly setup there should be a green outline around them.

For the `Options` category:  
Click on `Select a language` under `Game language` to see the available options. The first 2 letters are your game region, use EU for European copies of the game, US for American ones and JP for Japanese ones. Then simply find the option with the language you will play the game in, like English, French, Spanish... If a language is correctly selected there will be a green outline around it.  
Note: If you don't have any option when clicking on `Select a language` your game directories aren't properly setup, refer to the instructions above.  
Do NOT touch the `BCML Data Directory` unless you know what you're doing.  
Finally you want to setup your `Merged Export Directory`, aka where BCML will export the mod(s) after processing them. It differs if you want to play on console or emulator:
- On console you will want to move the ModPack to the SD card so I suggest to set it to an easily accessible directory like `C:/ModPack`.
- For Ryu set it to `C:/Users/YourUsername/AppData/Roaming/Ryujinx/sdcard/atmosphere/contents`.

Note: If you do not want to set the `Merged Export Directory` to your `C:` drive enable `Disable links for master mod` at the bottom right.  

If all your settings are correct they should all have a green outline. Here is an example of what a finished setup looks like:  

// image Charlie

Once your settings are correct you can click on the `Save` button at the bottom right to save your settings and go to BCML's main page.

## Installing Second Wind:

Download the latest release of Second Wind from our [Github](https://github.com/Nitr4m12/Second-Wind-Switch/releases/latest), make sure to get the `.bnp` and do NOT extract it. To install it you can simply double click on the file for it to open in BCML, drag and drop it in BCML's main window or use the `+` at the bottom right of BCML's `Mods` tab and navigate to the `.bnp`.  
After a few seconds, Second Wind will appear in the mod list. If you're planning to use other mods with Second Wind, make sure to keep it at the lowest priority (100), you can drag and drop mods in the mod list to reorder them after clicking `Show Sort Handles` at the bottom left (2nd button from the left), it shortcut is `Ctrl+S`.

## Launching the game with mods:

If you use Ryubing, launch it, `right-click on BotW > Manage Mods` and make sure that you have a mod named `01007EF00011E000` and that it is enabled. If it doesn't appear you have done something wrong, scroll up a bit and follow the guide again. If it appears congratulations, you can now launch the game and enjoy the mod!  
Note: the second folder `01007EF00011F001` may not appear in the Mod Manager due to it being modifications for the DLC part of the game, if the `01007EF00011E000` mod appears and `01007EF00011F001` is located next to it in the file explorer you can safely launch the game.

For console users you will have to move the mods to the micro SD card, but no worries you do not need extra software to load them.  
Start by heading to the folder you have set your `Merged Export Directory` to in BCML, earlier I have suggested to use `C:/ModPack`. You should see 2 folders named `01007EF00011E000` and `01007EF00011F001`, both containing a `romfs` folder. Simply move the `01007EF00011E000` and `01007EF00011F001` folders to `SD:/atmosphere/contents` (create the folders if necessary). You can now launch BotW and it will launch with mods from now on. If you want to play in vanilla you can delete the 2 folders you have moved to your SD card or hold the `L` button while launching BotW.

<details>
<summary>Click here to see the final layout of the mod on the micro SD card</summary>
<br>

     💾 SD:/
     ├─ 📂 atmosphere/
     │  ├─ 📂 contents/
     │  │  ├─ 📂 01007EF00011E000/
     │  │  │  ├─ 📂 romfs/
     │  │  │  │  ├─ 📜 ...
     │  │  ├─ 📂 01007EF00011F001/
     │  │  │  ├─ 📂 romfs/
     │  │  │  │  ├─ 📜 ...

</details>

To confirm that the mod works simply look at the game logo, it should say `Second Wind`, and if you have enabled the `Shrine Overhaul` all shrines will have a unique brand-new layout. Have fun!