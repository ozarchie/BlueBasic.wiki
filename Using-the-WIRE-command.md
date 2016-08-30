## Syntax

`WIRE P<0-2>(<variable>) | OUTPUT | INPUT | LOW | HIGH | READ <variable> | READ ADC <variable> | TIMEOUT <microseconds> | WAIT LOW <variable> | WAIT HIGH <variable> | WAIT <microseconds> | PULSE <variable> | END`

## Description

## Examples
1015 PINMODE P1(4) INPUT PULLUP
1020 WIRE P1(4) OUTPUT, HIGH, LOW, WAIT 1000, INPUT, PULSE B, OUTPUT HIGH, END

WIRE P0(0) OUTPUT HIGH, LOW, WAIT 1000, INPUT PULLUP PULSE B, OUTPUT HIGH

This line outputs a 1000us start pulse to the device attached to P0_0, and then reads back the sequence of pulses from the device info the array B. B can then we reassembled into the temperature value.

