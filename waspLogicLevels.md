## Basics
The WASP has fixed direction (except I2C_SDAx bidirectional) voltage level shifting between the cellular module and the signals on J5.  

The voltage on VEXT - J5 PIN 13 sets the GPIO logic voltage for the signals on J5. 
The voltage on VEXT can be supplied from the WASP or supplied from an external source connected VEXT 

### J5 logic signals
The following signals have level shifting

UART1_RXx  
UART1_TXx  
UART1_RTSx  
UART1_CTSxx  
UART1_DTRx  

UART2_RXx  	
UART2_TXx  

I2C_SDAx  
I2C_CLKx  

SPI_MOSIx  
SPI_CLKx  
SPI_CEnx  
SPI_MISOx  

GPIO7x  
GPIO2x  
GPIO8x  
GPIO21x  
GPIO38x  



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



