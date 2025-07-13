## Prerequisites: 
- A Nintendo Switch console
- A physical or digital copy of The Legend of Zelda: Breath of the Wild v1.6.0 and it DLCs (required for most mods including Second Wind)
- A 64-bit computer capable of reading/writing on a micro SD card running Windows or Linux with at least 20GB of free space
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

Once you have dumped your game and DLC in romfs format I suggest to put them in a folder you can easily access, like `C:/Games/Switch/Breath of The Wild/Game+Update/romfs` and `C:/Games/Switch/Breath of The Wild/DLC/romfs`.

## Optional - Installing Ryubing  

Ryubing, a Nintendo Switch 1 emulator, is a continuation project to the now discontinued Ryujinx. You can find a guide to set up the emulator including download links on [this page](https://git.ryujinx.app/ryubing/ryujinx/-/wikis/Setup-&-Configuration-Guide).  
If you want to play at higher resolution and framerate we recommend the [NX-Optimizer](https://www.nxoptimizer.com/games/breath-of-the-wild/) by MaxLastBreath, which you can also use on console if you want to.  

In order to dump your game first make sure that the game, update and DLCs are properly setup in the emulator, if that's the case when you launch the game it should say `ver. 1.6.0` and `DLC ver. 3.0` at the bottom right of the title screen just like when you dumped it.  
First, to dump the Game and Update right click on BotW on Ryu's main menu, head to `Extract Data > RomFS`, you will be prompted to select a folder to dump the RomFS into, I suggest to use `C:/Games/Switch/Breath of The Wild/Game+Update/romfs` (select the `romfs` folder), after a few seconds (or minutes) the operation will complete.  
// image 1

Now to dump the DLC you will have to follow the same operation: right click on BotW, `Extract Data > DLC RomFS`.  
// image 2

This time you will get asked DLC you want to dump, you only need the first one `01007EF00011F001`, select it and press `Continue`, you will be asked what folder you want to dump to, do NOT dump to the folder with your Game+Update romfs and instead create a new `romfs` folder, I suggest to use `C:/Games/Switch/Breath of The Wild/DLC/romfs`.  
// image 3

## Setting up BCML

First, bcml has 2 requirements, the first one being [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) that you can download by clicking on this direct link. To install it simply run the exe and wait for the setup to complete.  
The second requirement for bcml is [Python 3.8.10](https://www.python.org/downloads/release/python-3810/), if you are a Windows user you can download the Installer by clicking [here](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe).