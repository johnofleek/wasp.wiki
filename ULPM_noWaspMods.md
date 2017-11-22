### Objectives

To achieve lowest WASP current consumption
* without modifying the WASP board
* WASP input voltage 5V

### Setup
Connect 1M resistors to ground on all the unused IO on the header.

The reason this is necessary is that floating level shifter IO causes excess current flow between the level shifters and the WP when the WP core voltage is 0V (ULPM)


### Test procedure used
1. Apply a 5V 1.8A DC power supply to the WASP either via the USB ports or 5V pin on header
2. After the WP OS has booted shell into WP via the USB port (e.g. root@192.168.2.2) 
3. On the WP command line  
  3.1 root@swi-mdm9x15:\~\# pmtool bootOn timer 1000  
  3.2 root@swi-mdm9x15:\~\# pmtool shutdown  
4. Measure the supply current
 
### Test results
ULPM sleep current with 5V applied to the 5V input measures as <220uA 

### Construction

![](https://github.com/johnofleek/wasp/blob/master/WASPHeaderResistors.png)

![missing picture of resistors connected to wasp Header](https://github.com/johnofleek/wasp/blob/master/HeaderWithResistors_20171122_163259.jpg)