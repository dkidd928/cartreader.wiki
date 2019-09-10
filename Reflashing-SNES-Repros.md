If you have a repro made out of a SHVC-1J3M or SHVC-1A3M PCB and a 29F033 flashrom you can easily reflash it without desoldering the flashrom. For example when there has been an update of the translation patch.

For this you need to temporarily connect two wires from the flashrom to the cart edge connector. 
The solder bridges labled OE and WE on the blue pcb need to be OPEN while flashing and after your finished flashing you need to remove the wires and close the two solder bridges again before playing it in your SNES console.

![image](https://dl.dropboxusercontent.com/s/t5nrx9ripmsk9il/flash_A.JPG?dl=1)  

Then setup the Cartridge Reader Shield's jumpers like so.  

![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)   

In the main menu first select "Super Nintendo" and then choose either "HiROM repro" or "LoROM repro".  
To program the flashrom you need to erase it, then do the blankcheck and finally select write to flash it with your rom.   
While writing a rom to the flashrom the led should blink constantly until the flashing process is completed.   

If the flashrom acts weird it might be that you need to disable the sram chip.        

[![](https://dl.dropboxusercontent.com/s/3ibrpgwllnezj42/updtrepro.jpg?dl=1)](https://www.youtube.com/watch?v=r2SxECLrL4w)    

You could also solder in a switch that changes from the "play" to the "program" setup like this:

![image](https://dl.dropboxusercontent.com/s/e4f1v0tsjwb5wpj/flashcart29.jpg?dl=1) 

You can also reflash some Chinese repros that are build like this, you just have to connect the WE pin from the flashrom to the cart edge with a wire:

![](https://i.imgur.com/YSI1xRq.jpg)   