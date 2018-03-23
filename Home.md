Welcome to the wasp wiki!  

## WASP PCA   
![WASP TOP PIC MISSING](https://github.com/johnofleek/wasp/blob/master/WASPtop.png)

## General info

The WASP is intended to be a general purpose PCA for use with the Sierra Wireless WP series. The Sierra Wireless CF3 socketed module connector supports current 4G and 3G WP variants  

The current Sierra Wireless WP products (2017) contain an ARM processor which has an embedded linux operating system and the Legato framework preinstalled.  

See   
[Legato](http://legato.io)  
[Source](https://source.sierrawireless.com/)

##	Connectors
  
###     J1 Connect OTG 5V to internal power rail  
###	J2 SIM  
*	micro SIM connector  
*	side entry 
###	J3 GNSS connector (ufl)  
###     [J4 WASP / WP USB OTG port in USB device mode](../wiki/USB_deviceMode)
###     [J4 WASP / WP USB OTG port in USB host mode](../wiki/USB_hostMode)
###	[J5 30 pin 0.1” header](../wiki/WASP_J5_30W_header)  
###	J6 Cellular main connector (ufl) 
###     J7 Connect 3V7 (3V7_LO) regulator to WP VBATT
###     J8 Connect 3V3 rail to J5 header pin  
###     J10 Disable 3V7 regulator
###     J11 Disable 3V3 regulator
###     J12 WP BOOTn (SQUARE PIN)
###     J13 WP RESET_IN_N (SQUARE PIN)
###     J14 WP UIM1 DETECT (CF PIN 64 ROUND PIN) 
###     J15 WP ADC0 (CF PIN 25 SQUARE PIN)
###     J16 WP ADC1 (CF PIN 24 SQUARE PIN)
###     J17 WP BAT_RTC (CF PIN 21 SQUARE PIN)
###     J18 WP HSIC
###     J19 Connect power USB connector to internal power rail
###     J20 USB 5V power input  
* J20 can be used to power the WASP 5V power input if jumper J19 is attached.

  

##      Use guides  

###	[LEDs](../wiki/LEDs)
###     [WASP Power - supply voltages ](../wiki/waspPower)
###     [WASP Power - powering from external regulators ](../wiki/waspPowerExternalPower)
###     [WASP GPIO - setting the logic levels ](../wiki/waspLogicLevels)
###     [ULPM - Lowest possible current - modifications](../wiki/ULPM_minimumWaspCurrent)
###     [ULPM - Current consumption - no WASP mods.](../wiki/ULPM_minimumWaspMods)
###     [ULPM - Wake up sources](../wiki/ULPM_wakeUpSources)
###     [ULPM - RTC (Real Time Clock)](../wiki/ULPM_rtc)
###     [SLEEP mode - currentConsumption](../wiki/sleepMode)
###     [1-WIRE - adding 1-wire master to the WASP](../wiki/OneWire)
###     [I2C - connectivity](../wiki/I2C-connectivity)

