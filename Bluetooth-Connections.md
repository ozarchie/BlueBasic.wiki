## Syntax

`GATT SERVICE "<uuid>" ONCONNECT GOSUB <linenr>`

`GATT CLOSE`

## Description
The BLE Generic Attribute Protocol allows you to read, write, and access data seamlessly. It’s a protocol for handling generic attributes. It manages Writing and Reading these attributes, as well as notifications when an attribute changes state. It is only available when the two BLE devices are connected to each other. Once the data is exchanged, the connection should be closed. 


##Examples
// Identify the GATT Service 25FB9E91-1616-448D-B5A3-F70A64BDA73A

40 GATT SERVICE "25FB9E91-1616-448D-B5A3-F70A64BDA73A" ONCONNECT GOSUB 100

100 

70 GATT CLOSE