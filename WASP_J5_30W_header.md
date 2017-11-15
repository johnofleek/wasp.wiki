###	J5 30 pin 0.1” header functionality summary 
	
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

## Pinout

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
\**1 Warning only one 5V power source allowed  
\**2 default (on board regulator enabled , R16 fitted)  
\**3 sets IO voltage - See notes in WASP power paths  

## J5 Header pin out pictorial  

![header pin out missing](https://github.com/johnofleek/wasp/blob/master/WASP_J5pinout.png)

## WASP Top side   
![WASP TOP PIC MISSING](https://github.com/johnofleek/wasp/blob/master/WASPtop.png)


 
