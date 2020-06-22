The interface app is a digital, interactive representation of the physical table. The current key components are the data handling and communication with the table and the graphical user interface, which will be expanded upon further. The technology stack being used is Flask backend, React frontend ([CRA](https://github.com/facebook/create-react-app#create-react-app--) boilerplate), and SQL database. You can find the repo of the app [here](https://github.com/ayeshaali/RoboScopeApp).

## Pixel Matrix Database

The following pixel properties are maintained in a SQLite database: 
![db img](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/imgs/sql%20db.png)

## Hardware Communication

### USB Serial Protocol

Changes to the digital table will get encoded as commands, which will then get sent to the physical table. The physical table will then update to match the digital representation. To communicate with the table, we're using PySerial, a library that provides access to and support for serial connections. Based on the [PyDuino](https://github.com/lite-david/PyDuino) library, we have created our own serial processing format documented below:

[fill in with exact formatting/meaning of commands as we go]

* Commands begin with either `R` or `W` to indicate reading or writing respectively. Each command ends with `E` so that we can signal when a command is over
* Writing: `W` is followed by a list of one or more arrays containing information on height, color, etc about the updated pixels. 
  - For each pixel, an array `p` will be sent over serial in the following format:
    + `p[0]`: nodeID 
    + `p[1]`: pixelID 
    + `p[2]`: interaction byte
    + `p[3]`: motor position
    + `p[4]`/`p[5]`: two byte color format (RGB565)
    + See the [CAN bus msg](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol) format for more details
  - Upon being received by the translator, the array of pixel information is processed into an array of `Pixels` (where `Pixel` is a struct with the properties above) that can be then processed into CAN bus msgs as described in the [Data Pipeline](https://github.com/ThomasLengeling/RoboScope/wiki/Data-Protocol)
* Reading: `RE` is the full command to send
  - The returned information will be in the same format as the writing command 
    + `R`, followed by a list of pixels to update, `E`

### Websockets

Updates to the database from hardware input are made through consistent reading from the serial port through background threading. Updates to the app/visualization, are made through web sockets, specifically using Flask's Socket IO. 

## Interface Visualization

## Development/Debugging 

- To run the app, run `main.py` in the app/backend folder and go to `localhost:5000` to access app
- If any changes to the frontend are made, run `npm run build` once in the app/frontend folder

### Debugging
- Make sure to have an Arduino connected to the computer.
  + If you do have an Arduino connected but are getting an error that says `No such file or directory: '/dev/cu.usbmodem...'`:
    - in `serialcomm.py`, change the serial route to the route to your Arduino which can be found using the Arduino IDE
- Make sure to have flask installed on your computer. 


