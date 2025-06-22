## Prerequisites: 
- A Wii U console
- A physical or digital copy of The Legend of Zelda: Breath of the Wild v1.5.0 and it DLCs (required for most mods including Second Wind)
- A device (ideally a computer) capable of reading/writing an SD card running Windows, Linux or MacOS with at least 20GB of free space
- An SD card with at least 20GB of free space

## Modding your console:

First things first, regardless if you want to play mods directly on hardware or emulator, **you will need an hacked console**. Note that modding your console will not restrict any of it usage, and will in fact open new ones with mods, fan-hosted servers for online games like Pretendo etc.  
If your Wii U is already modded with Tiramisu feel free to head straight to the next section and continue with the guide.

We're aware that Aroma has been around for a while, but it implementation of Sdcafiine, the plugin to load mods on console, seems broken, with loading times up to 3.5x longer than on Tiramisu and random crashes, with no indication that the dev team is working on a fix, that's why as of today we still recommend Tiramisu.

To mod your console we recommend [this guide](https://web.archive.org/web/20240101140009/https://wiiu.hacks.guide/#/) but if you're more of a visual learner feel free to cross-reference it with a video (NOTE: do not follow a youtube guide blindly, in doubt prefer the guide linked earlier, and ALWAYS make a NAND backup).

## Dumping the game:

Now that you have modded your console with Tiramisu you will have to dump your copy of The Legend of Zelda: Breath of the Wild and transfer it to your PC (yes, even if you want to play mods directly on console). Note that the full dump is about 15GB, make sure to have at least 20GB free on both your SD card and PC. Dumping the game doesn't require any extra software/homebrew and you will be able to use this dump to play on emulator if you wish.  
Again, if you already have dumped your game using the Dumpling method (if that doesn't ring any bell in your mind you might want to take a look at the following instructions, the game needs to be in a specific format) you can skip to the next section.

First, make sure to disable auto power off and similar power saving features in your console's settings, the dumping process will take about 1 to 2 hours. Also make sure to insert your game disc if necessary and to install the necessary updates and DLCs. When launching BotW it should say version 1.5.0 and DLC 3.0 at the bottom right of the title screen.  
// insert screenshot of the title screen highlighting those numbers. Can be taken in Cemu, Nebroc's duty probably

Once this is done turn on your Wii U, head to the internet browser and type in this adress (you might want to bookmark it for future usage): https://dumplingapp.com/  
Click the "Launch Dumpling" button and wait a few seconds. If everything went right you should be on Dumpling's main menu. If it's not the case after a minute or two, power off your console by holding the power button and try again.  
// insert screenshot of dumpling's main menu, probably from the internet: https://www.youtube.com/watch?v=HHfzU-f2O4k

Now that you're here you want to select "Dump a game disc" or "Dump digital games" according to how you have the game and then BotW (or any other game you'd like to dump).  
After a few seconds you will be asked if you want to dump the update and DLC files, press A to select YES.  
// insert screenshot

Finally, you will be offered to change a few options, note that the default ones are what you want most of the time.  
Make sure that the Dump Destination is set to "SD - Unnamed / your sd card name" and to do the initial scan for required empty space. You can get the save from the account you want, and I suggest to leave "Merge Saves To Default Cemu User" to Yes.  
Once you're good with these settings use the D-pad to move the cursor to [Confirm] and press A. Now all you have to do is wait for a while for the dump to complete.  
// insert screenshots

Once the dump is complete, press [OK] and exit Dumpling. You can now safely power off the console, take the SD card out and put it in your PC. You should now have a folder name "Dumpling" at the root of your SD card, containing 3 sub-folders: "Games", "Updates" and "DLCs". Make sure that they all contain a non-empty folder called "Breath of the Wild". If this is the case, congratulations you have successfully dumped your game! You can now copy the "Dumpling" folder somewhere on your PC that you will remember (e.g C:/Games/WiiU).

## Setting up UKMM