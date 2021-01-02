To read a rom or savegame from an N64 cartridge you must first make sure you have the N64.txt copied to your SD card. You can download it [here][n64_txt].  

Next you need to setup the Cart Reader Shield's configuration switches like so:   

![image][switches]

Doublecheck that the voltage switch is set correctly to 3.3V for the N64.

Insert the N64 cartridge into the **50-pin** (N64) slot and power on the cart reader.
Now use the buttons to navigate through the menu.

Notes:  
- If you want to write a savegame from an emulator to the cartridge or if you want to play a savegame from a cartridge in an emulator you might need to [**byte/word swap**][byte_swap] it first.
  - To byte/word swap on Windows, you can download **saturnu's** [ED64-Saveswap][ed64ss_db]. For more details on this tool, you can reference [this post][ed64ss_edf] on the EverDrive Forum.
  - Alternatively, to byte/word swap on any other machine capable of running Python code, check out **ssokolow's** [N64-Saveswap][ssokolow].
- Rename any savegame you want to write so that its name does not have more than 8 characters. For example mario64.eep is ok but supermario64.eep is 4 characters too long, so the filename needs to be shortened.

[n64_txt]:    <https://raw.githubusercontent.com/sanni/cartreader/master/sd/n64.txt>
[switches]:   <https://dl.dropboxusercontent.com/s/6bufby2jxm57ujm/n64_jumper3v3.jpg?dl=1>
[byte_swap]:  <https://retrocomputing.stackexchange.com/questions/16131/what-does-byteswapped-and-bigendian-refer-to-in-the-context-of-video-game-ro>
[ed64ss_db]:  <https://www.dropbox.com/s/1kfzp0cowb0exmc/ED64-Saveswap.zip?dl=1>
[ed64ss_edf]: <http://krikzz.com/forum/index.php?topic=1396.0>
[ssokolow]:   <https://github.com/ssokolow/saveswap>