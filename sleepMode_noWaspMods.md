### Objectives

To achieve lowest WASP current consumption
* without modifying the WASP board
* WASP input voltage 5V

### Setup
Connect 1M resistors to ground on all the unused IO on the header.

The reason this is necessary is that floating level shifter IO causes excess current flow between the level shifters and the WP when the WP core voltage is 0V (ULPM)


### Construction

![missing picture of resistors connected to wasp Header](https://github.com/johnofleek/wasp/blob/master/HeaderWithResistors_20171122_163259.jpg)