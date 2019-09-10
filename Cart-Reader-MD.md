This hardware variant features just a single cartridge slot for the Sega Megadrive/Genesis. It also does not have a display nor buttons and everything is controlled through a PC.    

![image](https://dl.dropboxusercontent.com/s/poseqj81zc4ufel/mdreader_v2.gif?dl=1)     

#### Usage:
All rom and save files are loaded from and saved to the SD card. Make sure the names are not longer than 8 characters.  
On your PC install the [CH341 driver](https://github.com/sanni/cartreader/raw/master/extras/drivers/CH341SER.ZIP) and use the [the Cartreader Control.exe](https://github.com/sanni/cartreader/raw/master/extras/control/Cartreader%20Control.zip) program to control the Cart Reader MD. 

#### Updating the firmware:
This hardware variant runs the same Cart_Reader Arduino sketch as the other but before you upload you must do two code changes in Cart_Reader.ino

```
/******************************************
   Define Starting Point
******************************************/
// mainMenu, n64Menu, snsMenu, gbxMenu, segaMenu, flashMenu
#define startMenu segaMenu
```

```
/******************************************
   Define Output
******************************************/
// To use the Serial Monitor change
// enable_OLED to 0 and enable_Serial to 1
#define enable_OLED 0
#define enable_Serial 1
```

![image](https://dl.dropboxusercontent.com/s/5erhq67gyap8g0j/cartcontrol64.jpg?dl=1)   