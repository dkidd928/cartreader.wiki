The PIC12F629 needs to be flashed with the [snesCIC](https://github.com/mrehkopf/sd2snes) before soldering it to the Cart Reader PCB if you want to dump SA1 SNES games. Follow the link and click on the green "Clone or download" button and choose "Download zip". Then extract the zip and flash the snescic-lock-resync.hex found inside the /cic folder.    

- The easiest way would be to buy the PIC12F629 from http://www.buyicnow.com/it.php?i=114 (SOIC8 variant) and send them the snescic-lock-resync.hex file via email to buyicnow@gmail.com and ask them to flash the chip for you.    

- If you want to flash the PIC yourself you can buy a [PICkit3](https://www.ebay.com/itm/123877722574) or a similar programmer and an [SOIC 8 adapter](https://www.ebay.com/itm/1PCS-SOIC8-SOP8-to-DIP8-EZ-Programmer-Adapter-Socket-Converter-module-wide150mil/222122979750) from eBay to flash the PIC12F629. More info in this [forum post](https://forum.arduino.cc/index.php?topic=158974.msg4392425#msg4392425).      

![image](https://dl.dropboxusercontent.com/s/odla90ty5dgz15t/pickittt.jpg?dl=1)   
Pin 6 of the Pickit is not connected to anything.    
Manual: https://ww1.microchip.com/downloads/en/devicedoc/41190c.pdf    

- Or you can build a simple PIC flasher for the COM port using the schematic provided here but you need to adapt the pinout from the PIC16F84 to the PIC12F629. Usually newer laptops or USB to Serial adapters will not work though.  

![image](https://dl.dropboxusercontent.com/s/jn0gqsnjisbm8xg/pic_prog_schematic.gif?dl=1)      
Source: http://www.instructables.com/id/Simple-JDM-PIC-Programmer/    

![image](https://dl.dropboxusercontent.com/s/7c6ql87mu4dh70a/12f629.jpg?dl=1)   

In [WxPic](https://www.dropbox.com/s/2bkt0gb0l2i3uho/WxPic-V1.3.1R229-installer.exe?dl=1) choose "COM84 programmer for serial port" as interface type.   
You also need to copy this [PIC12F629.dev](https://www.dropbox.com/s/n6himyfqqhl4hbj/PIC12F629.dev?dl=1) file from MPLAB into the devices folder.   