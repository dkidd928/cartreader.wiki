You can reflash some Chinese repros that are built like this, you just have to connect the WE pin from the flashrom to the cart edge with a wire:

![](https://i.imgur.com/YSI1xRq.jpg)  

Setup the Cartridge Reader Shield's jumpers like so.  

![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)  

And then in the main menu first select "Super Nintendo" and then choose either "HiROM repro" or "LoROM repro".  
To program the flashrom you need to erase it, then do the blank-check and finally select write to flash it with your rom.   
While writing a rom to the flashrom the led should blink constantly until the flashing process is completed.   

If you have a repro made out of a SHVC-1J3M or SHVC-1A3M PCB and a 29F016, 29F032 or 29F033 flashrom you can easily reflash it without desoldering the flashrom. For example when there has been an update to the translation patch.

For this you need to disconnect the flashram's WE pin from VCC by removing the solder jumper and then connect the flashram WE pin to sram's WR pin. Now double check that the WE solder bridge is not closed and flash the chip like explained above.

![](https://dl.dropboxusercontent.com/s/xlesytl2sy6qbbk/29F032flashing.jpg?dl=1)  



 