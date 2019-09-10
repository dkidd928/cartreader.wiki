The Cart Reader runs on Arduino hardware so every time you want to update to a newer version you can flash it with the Arduino IDE.   

![image](https://dl.dropboxusercontent.com/s/ibq16x07bxi57bi/arduino.jpg?dl=1)  

After you have installed the Arduino IDE from [here](https://www.arduino.cc/en/Main/Software) you also need to download [the latest Cart Reader release](https://github.com/sanni/cartreader/releases).

Then download and install the [CH341 Serial to USB driver](https://github.com/sanni/cartreader/blob/master/extras/drivers/CH341SER.ZIP?raw=true).  
After successful installation of the driver there should be a CH340 entry in the device manager. This will also tell you what COM Port you need to select later on. 

![image](https://dl.dropboxusercontent.com/s/97iunza5yhed48v/devicemanager.jpg?dl=1)  

Next you have to copy all the libraries from the Cart Reader release you just download to your Arduino library folder e.g. C:\Users\sanni\Documents\Arduino\libraries.  
  
![image](https://dl.dropboxusercontent.com/s/cey4z7qd0ynlzxz/libs.jpg?dl=1)  

Then just double-click on the Cart_Reader.ino file to load the cart reader program into the Arduino IDE.  

Finally setup your Arduino Mega and press the arrow button to upload. The COM port can be different on your PC and needs to be the same as displayed in the Device Manager.  
  
![](https://dl.dropboxusercontent.com/s/uqp5goa6z40dseq/upload.jpg?dl=1)

If you have an older hardware version that only has one button you need to change the following setting at the beginning of Cart_Reader.ino like so:   
```
/******************************************
   Define Input
******************************************/
// If you are using the old version with only one button add // in front of the next line
//#define enable_Button2
```

If you want to lock the Cart Reader to just one system you can change the starting point of the menu:   

```
/******************************************
   Define Starting Point
******************************************/
// mainMenu, n64Menu, snsMenu, gbxMenu, segaMenu, flashMenu
#define startMenu n64Menu
```
