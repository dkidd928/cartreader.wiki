To read Nintendo Power cartridges you need the Adafruit Clock Generator installed and have the configuration switches set like so:  

![](https://dl.dropboxusercontent.com/s/rj9rf0dcyzeespw/snes_jumper.jpg?dl=1)   

After selecting the "NPower SF Memory" option found in the "Super Nintendo" sub-menu open the "Game Menu" and select the game you want to save to the SD card. Sometimes you might have to power-cycle the cart reader before it works. Also on occasion the NP cartridge gets so confused that you need to boot it up on a real SNES first before it will work in the cart reader again. 

You can also read/write the save game in this menu. 

There is also a stand-alone Arduino sketch just for reading/writing Nintendo Power cart available here that gives you a lot more control over the Nintendo Power cartridge: https://github.com/sanni/cartreader/tree/master/extras/npwriter