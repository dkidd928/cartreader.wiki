To unlock SA-1 cartridges you need both the Adafruit Clock Generator and the snesCIC installed.   
Set the config switches as shown in this picture(some carts seem to work better with CLK1 switch disabled though):  

![](https://dl.dropboxusercontent.com/s/rj9rf0dcyzeespw/snes_jumper.jpg?dl=1)   
It's very important to provide the Nintendo Cart Reader with a good and stable power source for dumping SA-1 games, not all USB ports will work. Best use a 5V phone charger with 1A or 2A but beware cheap Chinese 5V/1A phone chargers do not unlock SA-1 while an Amazon-branded 5V/1A does. An original iPhone charger works great too. So it really depends on the quality. 
You can also install a 470uF capacitor to improve the Cart Readers supply power and calibrate the Clock Generator like shown [here](https://forum.arduino.cc/index.php?topic=158974.msg4518921#msg4518921).   

![](https://images-na.ssl-images-amazon.com/images/I/51FY6qmN3QL._SY355_.jpg)  

Most times it needs a second try to unlock the SA1 cartridge. Simply power cycle the SA1 chip by switching the cart reader off and on again.    
