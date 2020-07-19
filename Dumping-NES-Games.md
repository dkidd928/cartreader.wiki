To read Nintendo/Famicom cartridges you need the [NES(or Famicom) to SNES adapter PCB](https://github.com/sanni/cartreader/tree/master/pcb/adapters) and have the configuration switches set like so:  

![](https://dl.dropboxusercontent.com/s/5np6jvcv7x6ilvl/flash_jumper.jpg?dl=1)     

Then you need to find the mapper and size information of the cartridge you want to dump in this [database](http://bootgod.dyndns.org:7777/search.php?browse=A).

The Cart Reader follows the no-intro standard and does not add any additional data to the dumped roms like an iNES header. In case you want to use the rom in an emulator you will have to add the iNES header manually using a program on your PC.   

https://github.com/dsedivec/inestool    
https://greg-kennedy.com/wordpress/2012/05/30/ines-header-fixer/   
http://bootgod.dyndns.org:7777/xml.php   

[![](https://dl.dropboxusercontent.com/s/kwkdufqsi11kigd/dumpnesgame.jpg?dl=1)](https://www.youtube.com/watch?v=7PWq-x4hxgM) 