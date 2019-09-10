To read or write a savegame from/to a N64 cartridge you must first make sure you have the N64.txt copied to your SD card. You can download it here: https://raw.githubusercontent.com/sanni/cartreader/master/sd/n64.txt  

Next you need to setup the Cart Reader Shield's configuration switches like so:   

![image](https://dl.dropboxusercontent.com/s/6bufby2jxm57ujm/n64_jumper3v3.jpg?dl=1)   

Doublecheck that the voltage switch is set correctly to 3.3V for the N64 .

Plug the N64 cartridge into the slot on the front and power on the cart reader.
Now use the buttons to navigate through the menu.  
All other savegame types can be backed up or written to in a similar manner.  

Notes:  
- If you want to write a savegame from an emulator to the cartridge or if you want to play a savegame from a cartridge in an emulator you might need to [byte/word flip](https://www.dropbox.com/s/1kfzp0cowb0exmc/ED64-Saveswap.zip?dl=1) it first.  
- Rename any savegame you want to write so that its name does not have more than 8 characters. For example mario64.eep is ok but supermario64.eep is 4 characters to long, so the filename needs to be shortend.  