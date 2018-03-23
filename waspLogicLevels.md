##Basics
The voltage on VEXT - J5 PIN 13 sets the GPIO logic voltage high.

The WASP has level shifting to the Cellular module on the following J5
I2C_SDAx
UART1_RXx
UART1_TXx
UART2_RXx	
UART2_TXx
I2C_CLKx
UART1_CTSxx
SPI_MOSIx
SPI_CLKx
SPI_CEnx
SPI_MISOx
GPIO7x
GPIO2x
GPIO8x
GPIO21x
GPIO38x
22			21	GND	
24			23		
26	GND		25		
28	UART1_RTSx	IN *	27	UART1_DTRx	IN *


### Default VEXT - J5 PIN 13 - configured as a 3V3 output
The WASP board has a 3V3 output linear regulator. 
The input power source for the regultator is connected to the WASP 5V bus.  
To configure the WASP to supply 3V3 to VEXT add jumper J8. 
There is a 5V input 3V3 output linear regulator on the WASP board that is connected to one side of J8.  
Net VEXT is on the other side of J8  
The voltage on VEXT sets the I2C / SPI / UARTs GPIO level shifters operating voltage.    
For details https://github.com/johnofleek/wasp/blob/master/waspPowerPath.png 


## Setting the GPIO voltage

 VEXT - J5 PIN 13 - configured as the WASP power supply input

The purpose of this configuration is to enable the WASP input and output signals on J5 to set to match external logic.  

To configure VEXT as an input remove jumper J8.  
VEXT voltage can be supplied from1.8V to 5V this sets the level shifted IO voltage.  
The current drawn by VEXT is low (mA).  



