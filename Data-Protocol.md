The RoboScope table consists of three primary parts: _the interface app, translator,_ and _the nodes_.

### Interface App
The [_Interface App_](https://github.com/ThomasLengeling/RoboScope/wiki/Interface-App) is the method in which to control the table. It consists of a graphical user interface to drive the table directly, as well as an API that allows 3rd party software to drive the table instead.

The app consists of a digital representation of the physical table. Changes to the digital table will get encoded as commands, which will then get sent to the physical table. The physical table will then update to match the digital representation.

### Nodes
The _nodes_ represents each node wired together with the [CAN Bus protocal](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol). Each node consists of 8 _urban pixels_, all being driven by a single Teensy.

### Translator
The _Translator_ is the name given to the Teensy that is directly connected to the _Interface App_ through USB-Serial, and the _Nodes_ through [CAN Bus](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol). The _Translator_ acts as an intermediary between the _Interface App_ and the _Nodes_, translating the serial command output from the _Interface App_ into the CAN Bus commands that the _nodes_ can understand. The _Translator_ also translates any CAN Bus feeds given to it by the _nodes_ to the _Interface App_

# The Data Pipeline
The general data pipeline, goes as follows. The _Interface App_ will first compute the changes to the table that need to be sent as a command to the _Nodes_. This involves not only finding out which pixels need to be changed, but the nodes the pixels are attached too.

For each pixel to change, the data follows this format
* nodeID x pixelID
* interaction byte
* motor height
* two byte color format (RGB565)
(see [Interface App USB Serial Protocal](https://github.com/ThomasLengeling/RoboScope/wiki/Interface-App#usb-serial-protocol))

An array of these changes will get sent to the _Translator_ through Serial. The _Translator will then convert each serial command into a CAN Bus output, and send the same data to the _nodes_
(see [CAN Bus Motor Control Message](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol#can-bus-motor-control-message))

The _nodes_ will then just have to listen for their respective nodeID, unique to each node, and follow the command for given to it.

### Feedback
When a user interacts with the physical table, such as when they press down on an urban pixel, the node the pixel belongs to, will construct a message to send the _Interface App_. The message will follow the same format as the data sent from the _Interface App_, except the interaction byte will be modified based on how the user interacted with the pixel. The node then sends the message through CAN Bus to the _Translator_ at which the _Translator_ relays that message through Serial to the _Interface App_.

From here the _Interface App_ can decide what course of action should be taken by the pixel based on that interaction, and send the corresponding command back.

Due to the scalable nature of the table and the speed limitations of the CAN Bus Protocol (see [CAN Bus FD](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol#can-bus-fd-flexible-data-rate)), relying on handling interactions by first checking with the _Interaction App_ may be too slow. As such, the nodes can cache the response commands given to them by the _Interaction App_ from previous interactions, and use those commands immediately when dealing with a repeated interaction. This forgoes the need to go back to the _Interaction App_. The node will send what it did back to the _Interaction App_ to ensure the digital representation of the table matches the physical, as well as potentially update the cached response command.

### Initialization
Before the table can enter the general data transfer pipeline, it must first be initialized. The _Interface App_ needs to first determine what the physical table looks like: number of pixels, shape. Then it must determine how the pixels are grouped into nodes on the table. The nodes on the table will have some unique ID. The placement of the nodes must correspond to the nodes on the digital table.

Once this has been established, the _Interaction App_ can start sending commands to the _nodes_. It is recommended that first commands sent, are cached commands, so that the nodes will have their default behaviors initialized.