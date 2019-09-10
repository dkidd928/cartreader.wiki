This hardware variant features just a single cartridge slot for N64. It also does not have a display nor buttons and everything is controlled through a PC.   

![image](https://dl.dropboxusercontent.com/s/wg947q9id0v4mhf/n64reader3.png?dl=1)   

#### Manual: 

![image](https://dl.dropboxusercontent.com/s/12e0605071wvsh2/n64reader_manual.jpg?dl=1)   

![image](https://placehold.it/15/00a600/000000?text=+)
Step 1) Copy the file [n64.txt](https://raw.githubusercontent.com/sanni/cartreader/master/sd/n64.txt) to the root of a microSD card and insert it into the Cart Reader 64.    
All rom and save files are loaded from and saved to the SD card. Make sure the names are not longer than 8 characters.    

![image](https://placehold.it/15/00ade7/000000?text=+)
Step 2) If you're dumping retail carts or Controller Paks make sure the eeprom switch is set towards the front, this enables a 1K pullup to VCC on the S_DAT line of the cartridge slot. For re-flashing repros disable the switch, just in case.   

![image](https://placehold.it/15/e60000/000000?text=+)
Step 3) This is the on/off switch. Towards the front is on.   

![image](https://placehold.it/15/fef900/000000?text=+)
Step 4)  Plug a N64 cartridge into the slot, the label faces the front. If you want to read/write a Controller Pak do not leave any cartridge in the slot. At all times only connect either a cartridge or a controller, not both. 

![image](https://placehold.it/15/ef4708/000000?text=+)
Step 5) On your PC install the [CH341 driver.](https://github.com/sanni/cartreader/raw/master/extras/drivers/CH341SER.ZIP)  

![image](https://placehold.it/15/ef4708/000000?text=+)
Step 6) Connect the Cart Reader 64 to your PC using a micro USB cable. IMPORTANT: Do not connect anything to the barrel plug!    

![image](https://placehold.it/15/ef4708/000000?text=+)
Step 7) Download and open the [the Cartreader Control.exe](https://github.com/sanni/cartreader/raw/master/extras/control/Cartreader%20Control.zip) program.

![image](https://placehold.it/15/ef4708/000000?text=+)
Step 8) Select the COM port the Arduino Mega inside the Cart Reader 64 got assigned and you should be greeted with the following screen:   

![image](https://dl.dropboxusercontent.com/s/5erhq67gyap8g0j/cartcontrol64.jpg?dl=1)   

The buttons at the bottom control the Cart Reader 64. With 0-6 you choose a menu option. With UP/DOWN you can browse pages in the filebrowser and Reset resets the Arduino Mega.   

If you want to dump a different cartridge unplug the Cart Reader 64 from your PC's USB port first, then change the cartridge. 

#### Updating the firmware:
This hardware variant runs the same Cart_Reader Arduino sketch as the other but before you upload you must do two code changes in Cart_Reader.ino

```
/******************************************
   Define Starting Point
******************************************/
// mainMenu, n64Menu, snsMenu, gbxMenu, segaMenu, flashMenu
#define startMenu n64Menu
```

```
/******************************************
   Define Output
******************************************/
// enable_OLED to 0 and enable_Serial to 1
#define enable_OLED 0
#define enable_Serial 1
```

