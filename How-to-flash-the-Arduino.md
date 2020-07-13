The Cart Reader's firmware is released as source code and needs to be compiled before flashing. Both can be done with the **Arduino IDE**.
Each Cart Reader release comes with a preconfigured and tested portable Arduino IDE tailored for that specific release which includes the Cart_Reader sketch as well as all the needed libraries and does not interfere with any previous Arduino installation. 

### To upload the firmware to the Cart Reader please follow these steps:    
**0)** Plug your Arduino Mega into a USB port. If the Cart Reader is already fully assembled the ON/OFF switch needs to be set to ON.    

**1)** Download and extract VX.X_Portable.zip from the [Releases](https://github.com/sanni/cartreader/releases) tab.   

![image](https://dl.dropboxusercontent.com/s/6s1fegtj00zocw5/portableardu.jpg?dl=1)  

**2)** Install CH341 drivers if needed by running SETUP.exe in the "CH341 Drivers" folder.    
After successful installation of the driver there should be a CH340 entry in the device manager(WIN+R devmgmt.msc). This will also tell you what COM Port you need to select later on.    

![image](https://dl.dropboxusercontent.com/s/97iunza5yhed48v/devicemanager.jpg?dl=1)  

**3)** Launch "arduino.exe" found in the "Arduino IDE Portable" folder you just extracted.     
  
![image](https://dl.dropboxusercontent.com/s/0tzlteob97jx76y/portableardu2.jpg?dl=1)  

**4)** In the Arduino IDE go File -> Sketchbook -> Card_Reader    

![image](https://dl.dropboxusercontent.com/s/8h2odn3s2p44ock/portableardu3.jpg?dl=1)  

**5)** Then Tools -> Port and select your Arduino. Also make sure the board is set to "Arduino/Genduino Mega or Mega 2560".   

![image](https://dl.dropboxusercontent.com/s/7o4wmh2rn4g2der/portableardu4.jpg?dl=1)  

**6)** Finally Sketch -> Upload     

![image](https://dl.dropboxusercontent.com/s/snc9gcm181xle6q/portableardu6.jpg?dl=1)  

If you get an error message while compiling it could be that you don't have permission to write in a folder needed by the compiler itself like C:\Temp.
In this case launch the Arduino IDE as Administrator and try again or download the Arduino installer: https://www.arduino.cc/en/Main/Software and then copy the two folders from "VX.X_Portable.zip\VX.X_Portable\Arduino IDE Portable\portable\sketchbook\" to "C:\Users\[yourusername]\Documents\Arduino" and launch the Arduino IDE from the newly created start menu entry. 