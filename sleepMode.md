Notes so far

Tested with Legato 16.10.3 and WP85

### sleep mode with radio off (still don't know how to make this stick after a power cycle)
cm radio off

### set outputs as output and low
```
echo 8 >  /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio8/direction
echo 0 > /sys/class/gpio/gpio8/value

echo 7 >  /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio7/direction
echo 0 > /sys/class/gpio/gpio7/value
```
### Logic input default states - unconnected / floating inputs
connect GPIO2 GPIO21 GPIO38 UART1_DTR to ground  
connect UART1_TX UART2_TX MISO via 1K to GND  (todo - try 1M)

### legato wake locks
Make sure all wake locks are off

### WASP SLEEP current measurement 
Measured current at VIN as per ULPM test
   1.65mA (WP 85 datasheet values 1.2mA to 1.6mA )  
  
Current profile is not constant and needs further investigation  

Todo - retest powered by 5V input
