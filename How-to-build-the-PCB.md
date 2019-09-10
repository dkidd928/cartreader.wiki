#### 1) Start by flashing the latest Cart Reader code to the Arduino like [shown here.](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino)    

#### 2) Next watch this video   
[![](https://dl.dropboxusercontent.com/s/1ivtzp2swtemqn6/buildytprev.jpg?dl=1)](https://www.youtube.com/watch?v=EgYQeU0MP-U)

#### 3) Now desolder transistor and 5V voltage regulator from Arduino board.   
Both parts are not needed anymore but you can keep them in case you want to use the Arduino Mega for something else sometime in the future.   
![image](https://dl.dropboxusercontent.com/s/38ad01xbej3k1rx/0.png?dl=1)   

#### 4) Solder SMD parts.     
Be careful the 22uF tantalum capacitor(positive side is marked with a line and faces the 22uF marking on the PCB) and the PIC microcontroller(dot on chip lines up with notch on PCB) have to be soldered in a certain orientation. The PIC also has to be [flashed with the snesCIC code](https://github.com/sanni/cartreader/wiki/Flashing-the-snesCIC) before you solder it to the PCB. The voltage regulator here is 3.3V, so you can't re-use the one you desoldered earlier. The 100nF capacitor and the resistors are not polarized and can be soldered in any orientation.    
![image](https://dl.dropboxusercontent.com/s/g3qb3azseqfexck/2.png?dl=1)   

#### 5) Solder the GBA slot, the switches, the male pin-headers and the female pin-headers for the clock generator and for the mSD and/or full-size SD module.    
![image](https://dl.dropboxusercontent.com/s/yl97fuhrrlc6qup/3.png?dl=1)   

#### 6) Solder SNES slot incl. the SNES spacer, Mega Drive slot, N64 slot and the two push buttons. Be careful not to short the pins of the buttons to the metal casing, which can easily happen if you use too much solder.    
![image](https://dl.dropboxusercontent.com/s/jkxocrokzlb6l33/4.png?dl=1)   

#### 7) Solder OLED and configure the two OLED solder jumpers depending on whether [pin 1 of the OLED is GND or VCC.](https://dl.dropboxusercontent.com/s/1lpkaau5pjib50o/oledtype.jpg?dl=0)    
![image](https://dl.dropboxusercontent.com/s/upuiektapg3g9vo/5.png?dl=1)   
![image](https://dl.dropboxusercontent.com/s/mftvmhs1y0o9hxg/oledconfig.jpg?dl=1)   

#### 8) Install the SD spacer using some double-sided sticky tape or hotglue and solder the legs of the LED as shown, be careful not to short anything.    
![image](https://dl.dropboxusercontent.com/s/d7zlxckfm56xcf7/6.png?dl=1)   

#### 9) Solder N64 controller plug.    
![image](https://dl.dropboxusercontent.com/s/vcujne7fzmb6r2v/7.png?dl=1)   

#### 10) Install the Adafruit Clock Generator and the SD module of your choice, both the microSD module and the full-size module have their own connector.   
![image](https://dl.dropboxusercontent.com/s/ehbay8k0ff79gdu/82.png?dl=1)   

![image](https://dl.dropboxusercontent.com/s/3mnnb0802d4k4j5/8.png?dl=1)   

#### 11) Solder a wire to connect the Arduino to the Cart Reader shield. In the video I add a 47uF capacitor here but a bigger 470uF soldered sideways is strongly recommended for SNES SA-1 carts.  
![image](https://dl.dropboxusercontent.com/s/7p3ienmtzifvnny/9.png?dl=1)   

#### 12) Plug-in the Arduino and screw the 15mm M3 spacers in place.   
![image](https://dl.dropboxusercontent.com/s/8hotst37hquqsnm/10.png?dl=1)   

#### 13) Screw the backplate and sidewall in place.   
![image](https://dl.dropboxusercontent.com/s/ogh7aae9hc8vi0l/11.png?dl=1)   

#### 14) Add the N64 slot sleeve.   
![image](https://dl.dropboxusercontent.com/s/ah4w1rtmmvp3avv/12.png?dl=1)   

#### 15) Pictures of a finished Cart Reader with battery add-on.     
![image](https://dl.dropboxusercontent.com/s/k1wewmbwp2yksuj/cartreader_finished%20%281%29.jpg?dl=1)   

![image](https://dl.dropboxusercontent.com/s/f3l3h7b92dbcmku/cartreader_finished%20%282%29.jpg?dl=1)   

![image](https://dl.dropboxusercontent.com/s/3sl3zx97azxotyg/cartreader_finished%20%283%29.jpg?dl=1)   