## Syntax

`GATT SERVICE "<uuid>" ONCONNECT GOSUB <linenr>`  
`GATT CLOSE`  

## Description
The BLE Generic Attribute Protocol allows you to read, write, and access data seamlessly. It’s a protocol for handling generic attributes. It manages Writing and Reading these attributes, as well as notifications when an attribute changes state. It is only available when the two BLE devices are connected to each other. Depending on the service, the client may need to respond, or to wait for further commands. Once the data is exchanged, the connection should be closed.  

-------------------------------------------------

##Examples
```
// Advertise the GATT Service 25FB9E91-1616-448D-B5A3-F70A64BDA73A and on connection call the subroutine  
40 GATT SERVICE "25FB9E91-1616-448D-B5A3-F70A64BDA73A" ONCONNECT GOSUB 100    
50 GATT CLOSE  
60 RETURN  
100 A = 10  
110 RETURN  
```