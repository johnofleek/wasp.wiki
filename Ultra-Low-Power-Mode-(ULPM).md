## Modifying the 000-632-02 WASP PCA to achieve lowest possible current operation

Goal - to achieve a WASP supply current < 50uA

 __WARNING - FAILURE TO MODIFY THE PCA CORRECTLY WILL DAMAGE THE WASP AND THE WPxxxx MODULE__

The board must be powered from a suitable external power supply. The power supply is directly connected to the WPxxxx module VBATT input. The external supply voltage and current capability must be compatible with the WASP and the WPxxxx.  

This modification
* Powers down the WASP 3V3 regulator down during ULPM. 
  * Saves ~120uA 
  * Timer wakeup is possible
  * J5 level translation is disabled as WP VCORE is off  
  * WP GPIO38 is active as an input - but level translation is off 
* Disables the WASP 3V7 regulator. 
  * Saves ~120uA
* Removing R23 and replacing with U5.  
  * Saves ~750uA. 
  * Disadvantage - if a software reboot occurs and no wake event is set the WASP may not turn back on  


In order to reduce current modifications are required to the PCA as follows
1. Remove R23
2. Add U5
3. Remove J1
4. Remove J19
5. Remove J7
6. Fit J8
7. Fit Mod. wire from C9 VCORE (1V8) to J5 PIN 25
8. Fit a jumper wire from J5 PIN 25 TO J11 round pin  

The following diagram indicates the wire modifications required to the PCA  

![lowPowerWaspPowerPath.png missing](https://github.com/johnofleek/wasp/blob/master/lowPowerWaspPowerPath.png)

## J5 Header pin out  

![WASP_J5pinout.png missing](https://github.com/johnofleek/wasp/blob/master/WASP_J5pinout.png)

## WASP top side  

![WASPtop.png missing](https://github.com/johnofleek/wasp/blob/master/WASPtop.png)

## Test procedure used
1. Apply a 3.9V 1.8A DC power supply between J5 PIN 5 and a ground pin
2. After the WP OS has booted shell into WP via the USB port (e.g. root@192.168.2.2) 
3. On the WP command line  
  3.1 root@swi-mdm9x15:\~\# pmtool bootOn timer 1000  
  3.2 root@swi-mdm9x15:\~\# pmtool shutdown  
4. Measure the supply current
 
## Test results
ULPM sleep current with 3.9V applied to the power input measures as <20uA 

