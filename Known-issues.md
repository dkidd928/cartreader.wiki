This is a list of bugs I have encountered so far.

Arduino Mega 2560  
- If the Arduino resets in 3.3V mode replace the 22uF tantalum on the Cart Reader PCB with a 47uF electrolytic capacitor.       
- The Arduino resets if it receives certain signals over USB. For example if you unplug a USB stick the Arduino might reset. 
- Some Arduinos need the brown out detection disabled to function with the switch set to 3.3V. To do this flash the Arduino using something like an [USBASP](https://www.ebay.com/itm/10-Pin-Convert-to-Standard-6-Pin-Adapter-Board-USBASP-USBISP-AVR-Programmer-USB/311565595115), [the libusbK driver](https://zadig.akeo.ie/) and this avrdude command: _"C:\Program Files (x86)\Arduino\hardware\tools\avr\bin\avrdude.exe" -C "C:\Program Files (x86)\Arduino\hardware\tools\avr\etc\avrdude.conf" -c usbasp -p atmega2560 -U efuse:w:0xFF:m_     

Battery Module    
- After plugging in the battery into the battery module you first need to plug in a USB power source at least once or it won't turn on.     
- Sometimes the battery module might not supply enough current for more power hungry applications and you will have to plug in a USB power source.     

Buttons     
- It's very easy to bridge the pins of the SMD push buttons with their metal case resulting in the Cart Reader automatically entering various submenus.     
- Sometimes the legs of the SMD push buttons don't get soldered properly to the PCB and therefore you can't select anything.    

Bus timmings    
- I don't have a logic analyzer nor an oscilloscope so all the bus timings are just guesses based on trial and error and far from correct which results in some odd behaviour now and then. Usually you can just give it a second try and it will work though.    

Cart Reader Shield    
- check that no solder connection has a higher resistance than ~0.6 Ohm, if it does you most likely have a cold joint and need to rework your soldering.    

Config switches   
- the inner contacts of the through-hole slide switches like On/Off and 3V/5V can corrode if they're not used for some time. You can measure this with a multimeter, the resistance will be above 1 Ohm. In this case you need to move the slide switch back and forth a couple of times to get rid of the corrosion or else it might have an influence on the Cart Readers behaviour.   

Eeprom adapter and write function
- The 27C322 stuff has not been fully tested, it does work but both the hardware and the software for it are still in a beta phase so use with caution.    

Filebrowser  
- To conserve memory you can only have a certain amount of files and folders, so if the file browser crashes maybe you have too many files/folders on the SD card.   
- Filenames should not be longer than 8+3 characters, again this is currently implemented to save memory.  
- Special characters should be removed from a filename.   
- Sometimes the file browser just displays a black screen, simply try again.   
- If there are files on the SD card not created by the Cart Reader the file browser might crash and only display garbage on the OLED instead of the file list.     

Game Boy   
- The Game Boy code was only tested with MBC1, MBC3 and MBC5.   

Game Boy Advance   
- Sometimes games with eeprom save don't dump correctly, the eeprom shares pins with the maskrom so it could be a timing issue that needs to be resolved.   
- The database for GBA rom size and save type might have some errors, you can also use http://www.advanscene.com/ to find out the needed information.   

Game Cartridges   
- make sure the edge connectors are clean and not corroded. A very light polish with Nevr-Dull and a cleaning with IPA can work wonders even a little bit of dirt can have a negative influence on dumping.      

N64  
- Most N64 slots on Aliexpress are 2.54mm instead 2.5mm, make sure you use the 3d printed part to help align the cartridge    
- CRC32 calculation of the rom takes way too long so it can be disabled in the code.    
- Dezaemon 3D sram is currently not supported.    
- If you read-out a flashram save game you need to power cycle the cartridge reader before you can do a write operation.   
- Sometimes reading/writing eeprom saves needs two tries before it succeeds.    
  
Nintendo Power SF Memory 
- Sometimes the cart reader fails to switch the NP cart into hirom all or game menu mode, simply power cycle and try again.  

Power Supply   
- Using some cheap chinese build USB chargers will result in various errors.    
- Some PC USB ports might not provide enough current for more power hungry tasks like SA1 cartridges.   

SD Card  
- microSD cards seem to be a lot slower than old full-size sd cards.  
- There are SD modules out there that are missing the voltage level converter.    
- I have a 128GB Kingston mSD card that always gets stuck at the beginning of writing a flashrom, not sure if there is a partition size limit or maybe some SD cards are just incompatible with the Arduino SD Fat library.          

Serial Monitor  
- If you use the serial monitor it will still say "Press Button" but what you need to do is send a single random character through the serial monitor.  

Super Nintendo   
- Roms with odd sizes like Final Fantasy 6(JAP) or Tales of Symphonia report a wrong filesize in their header and will be over-dumped if the correct size is not listed in the snes.txt file.  
- Some cartridges like SA1 only dump correctly if you're using a high quality 5V/1A mobile phone charger instead of the USB port of a PC.   
- For dumping SA1 carts sometimes it is helpful to set the CLK1 switch to off. Seems to be an issue in the current code where the pin is left floating.   