## Syntax

`WIRE P<0-2>(<variable>) | OUTPUT | INPUT | LOW | HIGH | READ <variable> | READ ADC <variable> | TIMEOUT <microseconds> | WAIT LOW <variable> | WAIT HIGH <variable> | WAIT <microseconds> | PULSE <variable> | END`

## Description
OUTPUT
INPUT
LOW
HIGH
READ
READ ADC
TIMEOUT
WAIT LOW
WAIT HIGH
WAIT
PULSE

## Examples

1015 PINMODE P1(4) INPUT PULLUP

1020 WIRE P1(4) OUTPUT, HIGH, LOW, WAIT 1000, INPUT, PULSE B, OUTPUT HIGH, END


This line outputs a 1000us start pulse to the device attached to P1_4, and then reads back the sequence of pulses from the device into the array B. B can then we reassembled into the temperature value.

