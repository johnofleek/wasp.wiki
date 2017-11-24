### Purpose
How to add a one wire host interface to the WASP  

### How to

Add a diode and resistor to the J5 expansion header as follows  

![1 wire diagram missing](https://github.com/johnofleek/wasp/blob/master/wasp1Wire.png)

### Testing 

This circuit was tested using the WASP LCD project. A maxim temperature probe was connected to the 1 wire interface  

### Limitations

This circuit is not optimum. The diode forward voltage drop will reduce the cable length it is possible to use. However there are many more optimised equivalent circuits documented on the internet.  
