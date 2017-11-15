USB Device mode is enabled by plugging a micro USB device cable into J4. 
The WP appears to the external host computer as a USB composite device - for example
•	USB CDC ACM + CDC ECM network and other ports depending on the WP configuration and host driver availability
•	Note that the WP can be configured to compositions that are not supported by Windows but work with Linux hosts
•	For details refer to WP and Legato documentation

USB Device mode - WASP 5V power input source options are
* J20 USB power connector is 5V power source  
  * remove link J1  
  * fit link  J19  
* J5 header is 5V power source  
  * remove link J1   
  * remove link J19  
* J4 USB OTG connector is 5V the power source   
  * fit link J1   
  * remove link J19  
