#### The Cart Reader shield for the Arduino Mega features SNES, Megadrive, N64 and GBA/GBC slots all on one pcb.   

### SD Card      

The sd card should be formatted to Fat32 and be reasonably fast, I'm using a 4GB SanDisk SDHC Class2 SD card. You also have to copy the files from https://github.com/sanni/cartreader/tree/master/sd to the root of the sd card.       
Formatting tools:     
- https://www.sdcard.org/downloads/formatter_4/   
- http://www.ridgecrop.demon.co.uk/index.htm?guiformat.htm   

### Slots     

![image](https://dl.dropboxusercontent.com/s/nc5lblrrf49sgxb/v17_slots.png?dl=1)   

![image](https://placehold.it/15/e60000/000000?text=+) Snes and Super Famicom   
![image](https://placehold.it/15/00ade7/000000?text=+) Sega Megadrive/Genesis   
![image](https://placehold.it/15/fef900/000000?text=+) Nintendo 64  
![image](https://placehold.it/15/00a600/000000?text=+) Game Boy, Game Boy Color, Game Boy Advanced    
![image](https://placehold.it/15/ef4708/000000?text=+) SD card (full-size, FAT32)    

Never change a cartridge while the Cart Reader is powered on and never insert more than one cartridge at the same time.    


### Power Options

![image](https://dl.dropboxusercontent.com/s/c61hmd5hwgwlc5q/power.png?dl=1)   

![image](https://placehold.it/15/fef900/000000?text=+) Hardware reset button(only present on some Arduinos)   
![image](https://placehold.it/15/00ade7/000000?text=+) USB port, connect to a PC or a mobile phone charger (5V, 1A)    
![image](https://placehold.it/15/e60000/000000?text=+) The barrel plug does not have a function anymore, DO NOT USE!!!     


### Configuration Switches

The little arrow printed on the pcb itself shows the direction the switch needs to be set to be enabled.    
By default all switches should be disabled and only enabled if explicitly instructed to do so.    
![image](https://dl.dropboxusercontent.com/s/z7vaga3nyo2gyji/switches.png?dl=1)   
![image](https://placehold.it/15/fef900/000000?text=+) Voltage select switch, right for 5V, left for 3.3V.   
5V devices: SNES, Megadrive, GB and GBC and 5V flashroms like the MX29F032, MX29F1610.   
3.3V devices: N64, GBA and 3.3V flashroms like the MX29L3211.   
![image](https://placehold.it/15/e60000/000000?text=+) Enables a 1K pull-up resistor if set to the right(only needed for N64 eeprom and controller).   
![image](https://placehold.it/15/00a600/000000?text=+) Switches the CLK0 line(extension clock) to the clock generator if set to the right.  
![image](https://placehold.it/15/00ade7/000000?text=+) Switches the CLK1 line(CPU clock) to the clock generator if set to the right.    


### Buttons

![image](https://dl.dropboxusercontent.com/s/qfavock36xj81ts/buttons.png?dl=1)  

![image](https://placehold.it/15/00ade7/000000?text=+) OLED display, all information will be displayed here.   

![image](https://placehold.it/15/00a600/000000?text=+) Button 1
- Press once to move the selection down.   
- Double-click to move the selection up.   
- Hold longer to execute current selection.  
- While inside the filebrowser you can go to the next page by moving the selection down once more after you reached the last item on the current page.   
- In a similar fashion you can go back one page by double-clicking while the first item is selected.   
- You can enter a folder by holding button 1 pressed longer.     
- You can go back to the SD's root folder by double-clicking until you reach the first selection of the first page and then double-clicking once more.    

![image](https://placehold.it/15/e60000/000000?text=+) Button 2   
- Press to execute current selection.    
- When in filebrowser mode enters a directory.   

### Video

[![](https://dl.dropboxusercontent.com/s/h2e08skmn9pbi2y/savegameyouprev.jpg?dl=1)](https://www.youtube.com/watch?v=r0J9Dplejjg)   