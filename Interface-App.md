The interface app is a digital, interactive representation of the physical table. The current key components are that the data handling and communication with the table and the visualization, which will be expanded upon further. The technology stack being used are Flask backend, React frontend ([CRA](https://github.com/facebook/create-react-app#create-react-app--) boilerplate), and SQL database. 

## Pixel Matrix Database

The following information is maintained in a SQLite database 
![db img](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/imgs/sql%20db.png)

## Hardware Communication

### USB Serial

To communicate with the Teensy, we're using PySerial, a library that provides access to and support for serial connections. Based on the [PyDuino](https://github.com/lite-david/PyDuino) library, we have created our own serial processing format documented below:

[fill in with exact formatting/meaning of commands]
 
### Websockets

Updates to the database from hardware input are made through consistent reading from the serial port through background threading. Updates to the app/visualization, are made through web sockets, specifically using Flask's Socket IO. 

