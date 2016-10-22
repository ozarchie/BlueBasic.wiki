## Syntax

`ADVERT|SCAN GENERAL|LIMITED`  
`ADVERT|SCAN NAME "<name>"`  
`ADVERT|SCAN "<service uuid>"`  
`ADVERT|SCAN CUSTOM "<sequence of 2-digit hex values>"`  
`ADVERT|SCAN END`  

## Description
Bluetooth Smart has two ways of communicating. The first one is using **advertisements**, where a BLE peripheral device broadcasts packets to every device around it. The receiving device can then act on this information or connect to receive more information. The second way to communicate is to receive packets using a connection, where both the peripheral and central send packets.

When a BLE peripheral device is in advertising mode, advertising packets are sent periodically on each advertising channel. The time interval between packets has both a fixed interval and a random delay. The advertising packet can contain a number of data packets as long as the total packet data does not exceed 26 bytes. Each data packet consists of one byte for the length of the packet, followed by the data. The first byte of the packet data indicates the type of data following in the packet.  The list below is a list of Advertising Data types commonly used by peripherals.  

| Description    | Value | 
--------|---------
| FLAGS | 0x01 |    
| INCOMPLETE_LIST_16BIT_SERVICE_IDS | 0x02 |  
| COMPLETE_LIST_16BIT_SERVICE_IDS | 0x03 |  
| INCOMPLETE_LIST_32BIT_SERVICE_IDS | 0x04 |  
| COMPLETE_LIST_32BIT_SERVICE_IDS | 0x05 |  
| INCOMPLETE_LIST_128BIT_SERVICE_IDS | 0x06 |  
| COMPLETE_LIST_128BIT_SERVICE_IDS | 0x07 |   
| SHORTENED_LOCAL_NAME | 0x08 |  
| COMPLETE_LOCAL_NAME | 0x09 |   
| TX_POWER_LEVEL | 0x0A |   
| DEVICE_ID | 0x10 |  
| SLAVE_CONNECTION_INTERVAL_RANGE | 0x12 |  
| LIST_128BIT_SOLICITATION_IDS | 0x15 |   
| SERVICE_DATA | 0x16 |   
| APPEARANCE | 0x19 |  
| ADVERTISING_INTERVAL | 0x1A |  
| MANUFACTURER_SPECIFIC_DATA | 0xFF |  

  
When a BLE peripheral device is responding to a **scan request**, the Scan Response packet has the same packet format as the advertisement, with the exception of the type on the higher layer indicating it’s a scan response instead of an advertisement. The scan response can provide the device name or other services not mentioned in the advertising packet.  

_**Beacons**_ are BLE peripherals that use advertisements exclusively, without allowing connections.

A device which is discoverable can either be in **Limited** Discoverable Mode or **General** Discoverable Mode. Limited Discoverable Mode is used to suggest that the device should have a high priority to scanning devices and often the advertising interval used when in this mode is faster than when in the General Discoverable Mode. A device will be in Limited Discoverable Mode for a limited time only and the core specification recommends this be no more than one minute.

The BlueBasic code in the BLE modules provides a number of pre-determined Services and Characteristics for communication
####Service    
Comms - 25FB9E91-1616-448D-B5A3-F70A64BDA73A  
####Characteristics    
Read  - D6AF9B3C-FE92-1CB2-F74B-7AFB7DE57E6D  // Subscribing to this characteristic dumps the Basic program  
Write - C3FBC9E2-676B-9FB5-3749-2F471DCF07B2  

-------------------------------------------------
-------------------------------------------------
### iBeacon Example
```
10 ADVERT GENERAL  
20 ADVERT NAME "Honda"  
30 ADVERT "25FB9E91-1616-448D-B5A3-F70A64BDA73A"  
40 ADVERT CUSTOM "FF 4C 00 02 15" "74 27 8B DA B6 44 45 20 8F 0C 72 0E AF 05 99 35" M "00"  
50 ADVERT END  
130 SCAN NAME "iBeacon"  
140 SCAN END  
```
--------------------------------------------------
### Custom Example
```
10 DIM A(5)
14 // Manufacturer specific data - [Flag, Data(4)]
15 A(0) = 0xFF  
20 A(1) = 3  
30 A(2) = 3  
40 A(3) = 240  
50 A(4) = 255  
60 ADVERT GENERAL  
20 ADVERT NAME "Sensor001"
70 ADVERT CUSTOM A  
80 ADVERT END  
```