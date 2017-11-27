### ULPM and the RTC

When in ULPM the WPx5xx module removes power from the internal RTC.  
  
There is an external power pin available for the RTC (BAT_RTC).  
  
The WPx5xx datasheet seems to indicate that the external operating voltage range of BAT_RTC is 2.0 to 3.25V and a current draw of around 5uA.

### Option 1 - power the RTC from an external rechargeable coin cell

### Option 2 - power the RTC from a local power supply

### Option 3 - don't power the RTC
Real time will be lost to the OS following an ULPM cycle. However if internet connectivity is available the time can be set with a legato app that accesses an ntp server.  
  
For example  
[Legato ntp server example](https://github.com/johnofleek/legatoNtp)

