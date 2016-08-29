## Syntax

`GATT SERVICE "<uuid>"`

`GATT CHARACTERISTIC "<uuid>" "<description>"`

`GATT [READ|WRITE|WRITENORSP|NOTIFY|INDICATE] <variable> [ONREAD GOSUB <linenum>][ONWRITE GOSUB <linenum>]`

`GATT END`

## Description

The BLE Generic Attribute Protocol allows you to read, write, and access data seamlessly. It’s a protocol for handling generic attributes. It manages Writing and Reading these attributes, as well as notifications when an attribute changes state. It is only available when the two BLE devices are connected to each other. To get the attributes, both devices need to exchange multiple packets, so the client discovers the services available and then reads their information. You can’t access GATT services and GATT characteristics when broadcasting because advertising is unidirectional.

Services, Characteristics and Descriptors are organised in a hierarchy with Services at the top and Descriptors at the bottom. Services contain one or more Characteristics. A Characteristic owns zero or more Descriptors because Descriptors are completely optional whereas a Service must contain at least one Characteristic.

A Service is a container for logically related Bluetooth data items. Those data items are in fact called Characteristics.

Characteristics are items of data which relate to a particular internal state of the device or perhaps some state of the environment which the device can measure using a sensor. Sometimes Characteristics represent configuration data such as the frequency at which you want something to be measured.