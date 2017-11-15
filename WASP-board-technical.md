## General info

The WASP is intended to be a general purpose PCA for use with the Sierra Wireless WP series. The Sierra Wireless CF3 socketed module connector supports current 4G and 3G WP variants  
The current WP products contain an ARM processor which has the Linux operating system and also a Legato framework preinstalled.  

See   
[http://legato.io]
[https://source.sierrawireless.com/] 

##	Connectors  

###	J6 	Cellular main connector (ufl)  

###	J3 	GNSS connector (ufl)  

###	J2	SIM  
*	micro SIM connector  
*	side entry

###	J5 30 pin 0.1” header 
	
#### Logic pins
Voltage translation on the following signals is set by the voltage on J5 VEXT. 
The direction is fixed by the voltage level translation hardware
*	SPI 		
*	I2C		
*	UART1 5 wire	
*	UART2 2 wire
*	Fixed direction inputs
*	Fixed direction outputs 

#### Power pins  
	Refer to power sections  

| PIN | FUNCTION | NOTES     | PIN | FUNCTION | NOTES |
| --- | -------- | -----     | --- | -------- | ----- |
| 0 | 5V         | IN or OUT \**1 | -1 | I2C_SDAx   | IO *  |
| 2 | UART1_RXx  | OUT *          | 1 | UART1_TXx   | IN *  |
| 4 | UART2_RXx	 | OUT * 	  | 3 |	GND         |       |	
| 6 | UART2_TXx	 | IN *	          | 5 | V_MODULE    | Default 3V7 OUT \**2 |
| 8 | I2C_CLKx   | IO *           | 7 | UART1_CTSxx | OUT * |
| 10 | SPI_MOSIx | OUT *          | 9 | SPI_CLKx    | IN *  |
| 12 | SPI_CEnx  | OUT *          | 11 | SPI_MISOx  | IN *  |
| 14 | GPIO7x    | OUTPUT *       | 13 | VEXT       | IN or OUT  \**3 |
| 16 | GND       |                | 15 | GPIO2x     | INPUT * |
| 18 | GPIO8x    | OUTPUT *       | 17 | GPIO21x    | INPUT * |
| 20 |           |                | 19 | GPIO38x    | INPUT * | 
| 22 |           |                | 21 | GND        |         |
| 24 |           |                | 23 |            |         |	 
| 26 | GND       |                | 25 |            |         |
| 28 | UART1_RTSx | IN *          | 27 | UART1_DTRx | IN *    |

\* Signalling voltage is set by the voltage on VEXT PIN 13  
\**0 Warning only one 5V power source allowed  
\**2 default (on board regulator enabled , R16 fitted)  
\**3 sets IO voltage - See notes in WASP power paths  


 
