To read/write Nintendo Power SF Memory cartridges you need the Adafruit Clock Generator installed and have the configuration switches set like so:  

![](https://dl.dropboxusercontent.com/s/rj9rf0dcyzeespw/snes_jumper.jpg?dl=1)   

### Dumping single games
After selecting the "NPower SF Memory" option found in the "Super Nintendo" sub-menu open the "Game Menu" and select the game you want to save to the SD card. Sometimes you might have to power-cycle the cart reader before it works. Also on occasion the NP cartridge gets so confused that you need to boot it up on a real SNES first before it will work in the cart reader again. 
You can also read/write the save game in this menu. 

### Reflashing the whole cartridge
To flash something new you need to go to the "Flash Menu" under "NPower SF Memory". Here you should make a backup of your existing mapping.map and flash.bin files and then write new bin/map files to the cart.
You can get the bin/map files either from another NP cart or you can create those files with the SF Memory Binary Maker: https://github.com/moldov/SF-Memory-Binary-Maker

SF Memory Binary Maker needs the first 512KB of your original 4MB NP flash dump in a file named menu.sfc that needs to be copied next its .exe. In SF Memory Binary Maker you got two options: either create a standalone map file from a single rom up to 4MB or you can add multiple roms and create a combined .bin and .map file. The sum of all the roms together can't exceed 3.5MB however since you still need 512KB for the menu. Roms need to be unheadered and have a valid checksum.    

If you don't want to use the Binary Maker you can also just flash the hi/lorom map from [here](https://github.com/sanni/cartreader/tree/master/sd) and then just directly flash one single rom (up to 4MB).    

In any case you should end up with a 512B map and 4MB bin file, rename both so their filenames are very short and without any special characters and copy them to the SD card. Then write the new flash and mapping files.

[![](https://dl.dropboxusercontent.com/s/1byktldhe506jmi/reflashnp.jpg?dl=1)](https://www.youtube.com/watch?v=Net09zG1Y9Y) 

In case you can't unlock your NP cart try this [stand-alone NP sketch for troubleshooting](https://github.com/sanni/cartreader/tree/ffc3e77dd4faf15612fc7435e824d1076fd145b6/extras/npwriter).
You can also install a 470uF capacitor to improve the Cart Readers supply power and calibrate the Clock Generator like shown [here](https://forum.arduino.cc/index.php?topic=158974.msg4518921#msg4518921).   