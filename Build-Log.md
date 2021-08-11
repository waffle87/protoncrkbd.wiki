## Parts 
Item | Count 
------------ | -------------
[1N4148 Diodes](https://lcsc.com/product-detail/Switching-Diode_LGE-1N4148W_C402213.html) | 42
[SK6812 Mini-E LEDs](https://www.aliexpress.com/item/4000475685852.html) | 42
[Kailh MX Sockets](https://www.aliexpress.com/item/4000019410050.html) | 42
[Proton-C](https://qmk.fm/proton-c/) | 2
[EC11 Rotary Encoders](https://www.digikey.com/en/products/detail/bourns-inc/PEC11R-4025F-S0024/4699199) | 2 
[PJ320A TRRS Jack](https://www.aliexpress.com/item/4000661212458.html) | 2
[Reset Switch](https://www.aliexpress.com/item/1255399892.html) | 2 
[4.7k Pullup Resistors](https://www.aliexpress.com/item/32979849787.html) (4K7 one) | 2
[AST1109MLTRQ Speakers](https://www.aliexpress.com/item/32558833519.html) | 2
[128x32 OLED Display](https://www.aliexpress.com/item/32794209149.html) | 2 
[MCU/OLED Sockets](https://www.aliexpress.com/item/32847384633.html) | 2 (40 pos. each, 48 needed)
[OLED Socket Pins](https://www.aliexpress.com/item/32855402975.html) | 1 (40 pos. each, 8 needed)
[MCU Millmax pins](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/3320-0-00-15-00-00-03-0/4147392) <br /> Alternatively, diode/resistor legs can be used | 48
Pimoroni Trackball [UK](https://shop.pimoroni.com/products/trackball-breakout) [EU](https://splitkb.com/collections/keyboard-parts/products/trackball-breakout) [NA](https://www.digikey.com/en/products/detail/pimoroni-ltd/PIM447/10246389) | 1

## Building
### LEDs (optional)
* Bridge jumper like this to use only per-key LEDs. Bridge other pad to use per-key LEDs coming from an LED strip. 
* Notched corner of LED ➔ Outlined pad on PCB. Note, the LEDs **are not consistently oriented** throughout the PCB. 
* WS2812 RGB Strip Header
    * D = Data 
    * G = GND
    * V = VCC 
* If you want to use an RGB strip and per-key LEDs, bridge the proper jumper as described above and run a small piece of wire from the data out pad on your RGB strip to the pin near the Bongo cat. 
### Diodes, Resistors, & Kailh Sockets
* Diodes have polarity; pay attention to orientation. 
* Tin one pad with solder.
* Reflow solder while placing diode on the PCB.
* Solder other diode pad. 
* Resistors do not have polarity. Solder in position. 
* Place hotswap sockets in place and apply solder liberally. Pay attention to the orientation. 
### Controllers & OLEDs
**Flash your controllers before soldering.** - [Compiled](https://github.com/ItsWaffIe/waffle_corne/releases/tag/6f599cf) [Source](https://github.com/ItsWaffIe/qmk_firmware/tree/waffle/keyboards/crkbd/keymaps/arm)
* Solder controllers in first (face down).
* Solder OLED displays in after. 
### Encoders (optional)
* Solder in applicable positions. Careful not to bridge the encoder pins with the LED pads below. 
