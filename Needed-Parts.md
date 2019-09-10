![image](https://dl.dropboxusercontent.com/s/gd748qjj1u6p8pz/blue.jpg?dl=1) 

# Parts list for building a single Cart Reader
Total Cost: ~$51-$64 depending on access to a 3d printer   

## Electronic components:    
Download [this excel file](https://www.dropbox.com/s/pzq9ccqypj1s9x5/LCSC_COM_BOM.xlsx?dl=1) and upload it [to lcsc.com](https://lcsc.com/user/bom), then click on the blue add-to-cart button.     
Total: $10 (new customers get a $4 coupon)    

In case something is out of stock at LCSC you can have a look at the "Parts list for building 10 Cart Readers" below.  

## Arduino modules:   
**Arduino Mega 2560:** https://www.aliexpress.com/item/32517341214.html      
**microSD Module(can be converted to full-size SD using [the optional SD PCB](https://github.com/sanni/cartreader/raw/master/extras/pcb/sd_adapter.zip) if needed):** http://www.ebay.com/itm/Micro-SD-Storage-Board-Mciro-SD-TF-Card-Memory-Shield-Module-SPI-For-Arduino-/261720518170?   
**OLED display(cart reader can work without a display using Serial Monitor too):** http://www.aliexpress.com/item/1pcs-0-96-white-0-96-inch-OLED-module-New-128X64-OLED-LCD-LED-Display-Module/32640136921.html   
**Clock Generator(only needed for some special SNES carts):** https://www.ebay.com/itm/123038197506   
Total: $16  

## Cartridge slots:    
**GB/GBA Slot:** https://www.aliexpress.com/item/For-Nintendo-DS-NDSL-GBA-Game-Cartridge-Card-Reader-Slot-Repair-Part/32679592016.html    
**N64 Slot:** https://www.aliexpress.com/item/32871023348.html    
**SNES Slot:**  https://www.aliexpress.com/item/62-Pin-2-5mm-Interval-Game-Cartridge-Slot-for-S-F-C-for-SNES-Console/32914744213.html?​      
**SEGA Mega Drive slot:** https://www.aliexpress.com/item/Thermostability-high-quality-64-Pin-connector-card-slot-for-For-SEGA-MEGA-DRIVE-MD-Genesis-game/32843805280.html or https://www.aliexpress.com/item/Replacement-64-Pin-Game-Cartridge-Slot-with-ear-for-SEGA-Genesis-Clone-Console/32952082207.html    
**N64 controller extension cable:** https://www.aliexpress.com/item/New-6FT-Controller-Extension-Cable-Cord-for-Nintendo-N64-NI5L/32599753298.html    
Total: $13   

## Cart Reader PCB:  
Upload the file [cartreader.zip](https://github.com/sanni/cartreader/raw/master/extras/pcb/cartreader.zip) to a PCB manufacturer like [JLCPCB](https://jlcpcb.com/quote). [Default settings](https://www.dropbox.com/s/06dnus50ikmsmya/pcb16.jpg?dl=0) are fine, just select the color you prefer.   
Total: $2 (if it's your first time ordering from JLCPCB you get free shipping)    

## 3D printed parts:
Upload the [combined STL file](https://github.com/sanni/cartreader/blob/master/extras/3dprint/combined_no_tabs.stl) to a 3d printer service like [Craftcloud3d](https://www.craftcloud3d.com/), select mm as units and PLA as material or print the [separate parts](https://github.com/sanni/cartreader/tree/master/extras/3dprint) yourself.     
Total: $14 (or free if you know someone with a 3D printer)

## Screws:   
five self-tapping M2x8 screws(eight for full enclosure): https://www.ebay.com/itm/153446789295 
three M3x15 female spacers(not needed if you build the full enclosure or the backplate_simple): http://www.ebay.com/itm/161851888098   
six M3x8 screws(not needed if you build the full enclosure or the backplate_simple): http://www.ebay.com/itm/172087163699   
five rubber feet: https://www.ebay.com/itm/192129706293    
Total: $6.36 
 
## Misc items:  
Two wires(~AWG24) to solder the Arduino to the Cart Reader PCB     
An SD card formatted to Fat32 using https://www.sdcard.org/downloads/formatter_4/   

*You can leave out any part you don't need and the Cart Reader will still work since it's built fully modular. The only things you definitely need are the Arduino Mega, an SD card module and the slot for the cartridge you want to dump or the controller extension cable in case of the N64 Controller Pak.*    

![image](https://dl.dropboxusercontent.com/s/20f143p01krurjs/white.jpg?dl=1)   

# Parts list for building 10 Cart Readers
Total cost: ~$28 per unit   

If you buy parts for 10 Cart Readers at once you only pay ~$280 which brings the price per unit down quite a bit thanks to economy of scale. This assumes that you have a 3D printer and a programmer for the PIC12F629 already. Prices may vary over time.  

| Category | Name | # of parts included | # of parts needed per Reader | Order this many times | Total price | Link |  
| --- | --- | --- | --- | --- | --- | --- | 
| Arduino | Arduino Mega | 1 | 1 | 10x | $89.20 | https://www.aliexpress.com/item/Mega-2560-CH340G-ATmega2560-16AU-Compatible-for-Arduino-Mega-2560/32517341214.html |  
| Arduino | Clock Generator | 1 | 1 | 10x | $34.05 | https://www.aliexpress.com/item/DC-3V-5V-CJMCU-5351-Si5351A-Si5351-I2C-Clock-Generator-Breakout-Board-Module-Signal-Generator-Clock/32960745386.html |  
| Arduino | micro SD Module | 1 | 1 | 10x | $3.60 | https://www.aliexpress.com/item/Micro-SD-card-mini-TF-card-reader-module-SPI-interfaces-with-level-converter-chip/1000001126725.html |  
| Arduino | OLED | 1 | 1 | 10x | $22.55 | https://www.aliexpress.com/item/Free-Shipping-White-Blue-Whiteand-Blue-color-0-96-inch-128X64-OLED-Display-Module-For-arduino/32713614136.html |  
| Cart slot | GBA cart slot | 10 | 1 | 1x | $14.67 | https://www.aliexpress.com/item/10PCS-For-Nintendo-DS-NDS-Game-Cartridge-Card-Reader-Slot-2-Repair-Part-For-GBA/32679616019.html |  
| Cart slot | MD cart slot | 10 | 1 | 1x | $18.32 | https://www.aliexpress.com/item/10pcs-Replacement-64-Pin-Connector-Game-Cartridge-Card-Slot-for-SEGA-Genesis-for-Mega-Drive-Clone/32818505280.html |  
| Cart slot | N64 Controller Extension | 10 | 1 | 10x | $14.90 | https://www.aliexpress.com/item/Data-NEW-Best-Price-6-Feet-Durable-Extended-Extension-Cable-Cord-for-Nintendo-64-N64-Controller/32908171331.html |  
| Cart slot | N64 cart slot | 10 | 1 | 1x | $16.86 | https://www.aliexpress.com/item/10PCS-50Pins-Slot-for-Sega-Mark-III-Or-For-N64-Game-Cartridge-for-Nintendo-64-Console/32840171489.html |  
| Cart slot | SNES cart slot | 10 | 1 | 1x | $20.03 | https://www.aliexpress.com/item/for-SFC-SNES-Card-Slot-2-5mm-Interval/32628476315.html |  
| Case | 3D Print | 1 | 1 | 10x | $6.00 | 130g PLA and 20h print time total for 10 sets. https://github.com/sanni/cartreader/blob/master/extras/3dprint/combined_no_tabs.stl 
| Case | Rubber feet | 100 | 5 | 1x | $1.34 | https://www.ebay.com/itm/192129706293 |  
| Case | M2x8 screw | 20 | 5 | 3x | $3 | https://www.ebay.com/itm/153446789295 |  
| Case | M3*15 female spacer | 50 | 3 | 1x | $2.56 | https://www.ebay.com/itm/161851888098 |  
| Case | M3x8 screw | 50 | 6 | 1x | $2.48 | https://www.ebay.com/itm/172087163699 |  
| Electronics | 100nF capacitor | 100 | 1 | 1x | $1.09 | https://www.ebay.com/itm/252695909535 |  
| Electronics | 10K resistor | 100 | 2 | 1x | $0.99 | https://www.ebay.com/itm/351519727467 |  
| Electronics | 1K resistor | 100 | 1 | 1x | $0.99 | https://www.ebay.com/itm/301723802475 |  
| Electronics | 1x40 male pinheader | 20 | 3 | 2x | $2.88 | https://www.ebay.com/itm/351496412657 |  
| Electronics | 1x6 female pinheader | 20 | 1 | 1x | $1.45 | https://www.ebay.com/itm/322909841013 |  
| Electronics | 1x7 female pinheader | 10 | 1 | 1x | $1.28 | https://www.ebay.com/itm/291916775614 |  
| Electronics | 220R resistor | 100 | 3 | 1x | $0.99 | https://www.ebay.com/itm/191674303848 |  
| Electronics | 22uF Tantalum 0805 | 10 | 1 | 1x | $1.65 | https://www.ebay.com/itm/302067970928 |  
| Electronics | AMS1117 | 12 | 1 | 1x | $0.99 | https://www.ebay.com/itm/301724229757 |  
| Electronics | 470uF capacitor | 10 | 1 | 1x | $1.83 | https://www.ebay.com/itm/252622023449 |  
| Electronics | PIC12F629(flash with snesCIC) | 10 | 1 | 1x | $4.47 | https://www.ebay.com/itm/351493997553 |  
| Electronics | RGB LED | 20 | 1 | 1x | $2.04 | https://www.ebay.com/itm/351492942441 |  
| Electronics | SMD push button (4.3MM) | 50 | 2 | 1x | $1.87 | https://www.aliexpress.com/item/4-4-1-5MM-4x4x1-5H-1-5MM-SMD-4-Waterproof-copper-head-Touch-micro-switch/2024658734.html |  
| Electronics | THT slide switch | 50 | 5 | 1x | $1.58 | https://www.aliexpress.com/item/50PCS-YT1998Y-SK12D07-Toggle-Switch-3Pin-PCB-2-Position-1P2T-SPDT-Miniature-Slide-Switch-Side-Knob/32827322833.html | 
| PCB | Cart Reader PCB | 10 | 1 | 1x | $9.41 | https://jlcpcb.com/quote https://github.com/sanni/cartreader/raw/master/extras/pcb/cartreader.zip 