### Objective

Configure the WASP and WP so the lowest possible current is consumed when the WP enters SLEEP mode

### Tested on 
| OS | Modem(s) |
| --- | --- |
| 16.10.3_7776bb75a488e0db67b0d24975b46dd0_modified| WP8548 |

### Configuration

#### sleep mode with radio off  
In a WP shell send command  
```
cm radio off  
```

Note - still don't know how to make this stick after a power cycle  

#### Set outputs as output and low
```
echo 8 >  /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio8/direction
echo 0 > /sys/class/gpio/gpio8/value

echo 7 >  /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio7/direction
echo 0 > /sys/class/gpio/gpio7/value
```
#### Logic input default states - 
Connect the following unconnected / floating input signals to ground (GND) via a 1M resistor 
* GPIO2 
* GPIO21  
* GPIO38 
* UART1_DTR
* UART1_RTS
* UART1_TX
* UART2_TX
* MISO

#### USB state setting
USB-SS - disconnect any cable plugged into J4 USB OTG  
USB active - cable plugged into WASP USB OTG and into a Host - host able to ping WP

#### Legato wake locks
Make sure all wake locks are off. For example disable (stop or uninstall) the debug app and any other app that wakes the WP. 

### WASP SLEEP current measurement
_Note_ The following results were measured on a modified WASP board where R23 was removed and U5 fitted. This reduces the current consumption of the WASP by 0.75mA

#### 3V9 operation - USB inactive 
* Powered from a 3V9 supply
* WASP configured as per ULPM lowest current test 
* 5V regulator off
* 3V3 regulator on
* USB-SS mode  (USB inactive cable disconnected)
* WP configured in Airplane mode (cm radio off)


_Result_  <1.33mA    (WP 85 datasheet values 1.2mA to 1.6mA)


#### 5V operation - USB inactive
* Powered from a 5V supply  
* WASP configured as per normal 5V operation 
* 5V regulator on
* 3V3 regulator on
* USB-SS mode  (USB inactive cable disconnected)
* WP configured in Airplane mode (cm radio off)

_Result_    <1.5mA



#### 3V9 operation - USB active
* Powered from a 3V9 supply
* WASP configured as per ULPM lowest current test 
* 5V regulator off
* 3V3 regulator on
* USB-Active mode  (USB inactive cable connected)
* WP configured in Airplane mode (cm radio off)

_Result_    < 39mA   (WP 85 datasheet values 34 to 40mA )  

#### 5V operation - USB active  
* Powered from a 5V supply  
* WASP configured as per normal 5V operation 
* 5V regulator on
* 3V3 regulator on
* USB-Active mode  (USB inactive cable connected)
* WP configured in Airplane mode (cm radio off)

_Result_    < 40.3mA

