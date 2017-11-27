### ULPM and the RTC

When in ULPM the WPx5xx module removes power from the internal RTC.  
  
There is an external power pin available for the RTC (BAT_RTC).  
  
The WPx5xx datasheet seems to indicate that the external operating voltage range of BAT_RTC is 2.0 to 3.25V and a current draw of around 5uA. 

In ULPM if the BAT_RTC voltage changes - the current into BAT_RTC increases to around 200uA then after ~5 seconds returns to 5uA.  
  
When the WP module first enters ULPM the current occasional increases to 20uA. After a short while the current settles to a steady 5uA.

### Option 1 - power the RTC from an external rechargeable coin cell

J17 is 0.1" pitch
Square pad is the +ve cell terminal  
Round pad is the 0V terminal  
Refer to the WP datasheet for the voltage range and charging capability  

Measured current into BAT_RTC during ULPM 5uA

### Option 2 - power the RTC from a local power supply  


J17 is 0.1" pitch
Square pad is the +ve terminal  
Round pad is the 0V terminal  
Be careful of the WP BAT_RTC voltage range and charging capability  

The following example has been tested on the WP8548. It connects the 3V3 local supply to WP BAT_RTC pin via a diode and resistor  

![WASPtopside_RTC.png](https://github.com/johnofleek/wasp/blob/master/WASPtopside_RTC.png)

Measured diode current when in normal mode 2.5uA  
Measured diode current when in ULPM mode 5uA  
  (of course the 3v3 regulator was enabled and hence was consuming ~120uA from VIN)  


### Option 3 - don't power the BAT_RTC  
Real time will be lost to the OS following an ULPM cycle. However if internet connectivity is available the time can be set with a legato app that accesses an ntp server.  
  
For example  
[Legato ntp server example](https://github.com/johnofleek/legatoNtp)

