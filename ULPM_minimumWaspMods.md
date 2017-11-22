### Objectives

To achieve lowest WASP current consumption
* without modifying the WASP board
* with a WASP input voltage of 5V
* leaves the Level translator powered (although this is pointless as the V_CORE voltage is 0)

### Setup
Connect 1M resistors to ground on all the unused IO on the J5 header (see pictures below).

The reason this is necessary is that floating the level translator IO causes excess current flow between the level translator and the WP when the WP core voltage is 0V (ULPM)

Remove R23 and replace with U5 - this saves ~750uA current flowing from a WPx5xx pull up current source on the _ON input


### Test procedure used
1. Apply a 5V 1.8A DC power supply to the WASP either via the USB ports or 5V pin on header
2. After the WP OS has booted shell into WP via the USB port (e.g. root@192.168.2.2) 
3. On the WP command line  
  3.1 root@swi-mdm9x15:\~\# pmtool bootOn timer 1000  
  3.2 root@swi-mdm9x15:\~\# pmtool shutdown  
4. Measure the supply current
 
### Test results
ULPM sleep current with 5V applied to the 5V input measures as < **260uA** 

### Construction

![](https://github.com/johnofleek/wasp/blob/master/WASPHeaderResistors.png)

![missing picture of resistors connected to wasp Header](https://github.com/johnofleek/wasp/blob/master/HeaderWithResistors_20171122_163259.jpg)