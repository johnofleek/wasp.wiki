## Basics
The WASP has fixed direction (except I2C_SDAx bidirectional) voltage level shifting between the cellular module and the signals on J5.  

The voltage on VEXT - J5 PIN 13 sets the GPIO logic voltage for the signals on J5. 
The voltage on VEXT can be supplied from the WASP or supplied from an external source connected to VEXT 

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



### VEXT as an 3V3 output 
To configure the WASP to supply 3V3 to VEXT add jumper J8

When VEXT is configured as an output the logic levels on J5 are 3V3



### VEXT as an input
To configure VEXT as input remove jumper J8

The purpose of this configuration is to enable the WASP input and output signal voltages on J5 to be set to match externally connected logic.  

VEXT voltage can be supplied from 1.8V to 5V 
The voltage on VEXT sets the logic levels on J5 to the voltage on VEXT  
The current drawn by VEXT is low (mA).  



For details of power routing see https://github.com/johnofleek/wasp/blob/master/waspPowerPath.png 