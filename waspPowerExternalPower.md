### Purpose
To describe how to disable all WASP on board regulators and power WP and level translators from external power sources 

### WASP power 3V7 regulator disable 

1. Remove J7 - disconnects 3V7 regulator output from WP VBATT (NET V_MODULE) J5 - PIN 5  
2. Fit J10 - disables 3V7 regulator  
3. Power the WP module directly from J5 - PIN 5 (NET V_MODULE)  

Note that this modifications removes the LED power source (NET 3V7_LO) - If LED function is required then as an alternative
1. Remove J7 - disconnects 3V7 regulator output from WP VBATT (NET V_MODULE) J5 - PIN 5  
2. Remove J10 - enables 3V7 regulator  - now only powering LEDs
3. Power the WP module directly from (NET V_MODULE) J5 - PIN 5
4. Power the 5V rail (say J5 -Pin 0) from a suitable source - any voltage > 3V7 should work as only the LEDs are being supplied via this power input 

### WASP power 3V3 regulator disable

1. Remove J8 - disconnects 3V3 regulator output from Level translators (NET VEXT) - J5 PIN 13  
2. Fit J11 - disables 3V3 regulator  
3. Power the level translator directly via (NET VEXT) J5 - PIN 13


## WASP top side  

![WASPtop.png missing](https://github.com/johnofleek/wasp/blob/master/WASPtop.png)