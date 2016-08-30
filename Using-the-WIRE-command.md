## Syntax

`WIRE P<0-2>(<variable>) | OUTPUT | INPUT | LOW | HIGH | READ <variable> | READ ADC <variable> | TIMEOUT <microseconds> | WAIT LOW <variable> | WAIT HIGH <variable> | WAIT <microseconds> | PULSE <variable> | END`

## Description
1. OUTPUT
2. INPUT
3. LOW
4. HIGH
5. READ
6. READ ADC
7. TIMEOUT
8. WAIT LOW
9. WAIT HIGH
10. WAIT
11. PULSE

## Examples

1015 PINMODE P1(4) INPUT PULLUP

1020 WIRE P1(4) OUTPUT, HIGH, LOW, WAIT 1000, INPUT, PULSE B, OUTPUT HIGH, END


This line outputs a 1000us start pulse to the device attached to P1_4, and then reads back the sequence of pulses from the device into the array B. B can then we reassembled into the temperature value.

