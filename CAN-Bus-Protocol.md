# CAN Bus Protocol

A Controller Area Network (CAN bus) is a robust vehicle bus standard designed to allow microcontrollers and devices to communicate with each other's applications without a host computer. It is a message-based protocol, designed originally for multiplex electrical wiring within automobiles. For each device, the data in a frame is transmitted sequentially but in such a way that if more than one device transmits at the same time the highest priority device is able to continue while the others back off. Frames are received by all devices, including by the transmitting device.

CAN is a multi-master serial bus standard for connecting Electronic Control Units (ECUs) also known as nodes. Two or more nodes are required on the CAN network to communicate. A node may interfaces to devices from simple digital logic to an embedded computer running extensive software. All nodes are connected to each other through a physically conventional two-wire bus. The wires are a twisted pair with a 120 Ω (nominal) characteristic impedance.

Each node requires a microprocessor. The host processor decides what the received messages mean and what messages it wants to transmit.

- Receiving: the CAN controller stores the received serial bits from the bus until an entire message is available, which can then be fetched by the host processor (usually by the CAN controller triggering an interrupt).
- Sending: the host processor sends the transmit message(s) to a CAN controller, which transmits the bits serially onto the bus when the bus is free.

- Receiving: it converts the data stream from CANbus levels to levels that the CAN controller uses. It usually has protective circuitry to protect the CAN controller.
- Transmitting: it converts the data stream from the CAN controller to CANbus levels.

Each node is able to send and receive messages, but not simultaneously. A message or Frame consists primarily of the ID (identifier), which represents the priority of the message, and up to eight data bytes. 

Server and Motor controllers have two types of Can Bus transceivers. The transceivers servers as an interface between a CAN protocol controller and the physical two-wire CAN Bus;

- Can Bus FD [MCP2562FD](https://www.microchip.com/wwwproducts/en/MCP2562FD)
- Can Bus 2.0 [MCP2562](http://ww1.microchip.com/downloads/en/devicedoc/20005167c.pdf)


![Can Bus Protocol](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/Designs/CanBus/can_bus_protocol.png)

## Can Bus FD (Flexible Data rate)

The MCP2561/2FD is a second-generation high-speed CAN transceiver from Microchip Technology Inc. It guarantees Loop Delay Symmetry in order to support the higher data rates required for CAN FD. The maximum propagation delay was improved to support longer bus length. The device meets the automotive requirements for CAN FD bit rates exceeding 2 Mbps, low quiescent current, electromagnetic compatibility (EMC), and electrostatic discharge.

- 2, 5 and 8 Mbps Operation
- Supply Pin to Interface Directly to CAN Controllers and Microcontrollers with 1.8V to 5.5V I/O
- Maximum Propagation Delay: 120 ns
- Data package size 32 bytes

## CanBus 2.0

The MCP2562 is a CAN BUS protocol 2.0.

- Speeds up to 1Mb/s
- Data package size 8 bytes 


## CAN Bus Motor Control Message

![CAN Bus Protocol](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/Designs/CanBus/25042020_CANBus.png)

Each CAN Bus msgs is composed of a msg-id and 4-byte data package. Several individuals CAN Bus msgs can be sent in a single CAN Bus package, for example, the CAN Bus FD has a maximum data size of 32 bytes, which means we can send 8 Can Bus msgs in a single CAN Bus FD package.

![CAN Bus data](
https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/Designs/CanBus/25042020_CANBusData.png)

- Msg-id
  - The msg-id is the specific motor id to be controlled. 
- 4 unsigned byte per motor control msg.
- Unsigned byte ranges from 0 - 255.
  - 2 bytes for Color Manipulation
    - 16-bits color range that displays 65,536 colors.
  - 1 byte for motor height
  - 1 byte for interaction values
    - 0 ~ Enable - on/off
    - 1 ~ Push - on/off
    - 2 ~ Pull - on/off
    - 3 ~ Touch - on/off
    - 4 ~ Limit Switch - on/off 
    - 5 ~ Enable RX/TX - on/off
    - 6 ~ Direction -  0/up
    - 7 ~ Direction - 0/down