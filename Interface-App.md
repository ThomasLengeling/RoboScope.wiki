The interface app is a digital, interactive representation of the physical table. The current key components are the data handling and communication with the table and the visualization, which will be expanded upon further. The technology stack being used is Flask backend, React frontend ([CRA](https://github.com/facebook/create-react-app#create-react-app--) boilerplate), and SQL database. You can find the repo of the app [here](https://github.com/ayeshaali/RoboScopeApp).

## Pixel Matrix Database

The following information is maintained in a SQLite database: 
![db img](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/imgs/sql%20db.png)

## Hardware Communication

### USB Serial Protocol

To communicate with the _translator_ Teensy, we're using PySerial, a library that provides access to and support for serial connections. Based on the [PyDuino](https://github.com/lite-david/PyDuino) library, we have created our own serial processing format documented below:

[fill in with exact formatting/meaning of commands as we go]

* Commands begin with either `R` or `W` to indicate reading or writing respectively. Each command ends with `E` so that we can signal when a command is over
* Writing: `W` is followed by a list of one or more arrays containing information on height, color, etc about the updated pixels. 
  - Each pixel array `p` will be in the following format:
    + `p[0]`: nodeID x pixelID 
      - The CAN bus msg identifier has 11 bits
      - For the current table, nodeID ranges from 0-11 and pixelID from 0-8, which we can fit in 8 bits
      - For the future, for the given node size, we can have 256 nodes
    + The following 3 elements will be in the same format as the CAN bus msg described [here](https://github.com/ThomasLengeling/RoboScope/wiki/CAN-Bus-Protocol)
    + `p[1]`: interaction byte
    + `p[2]`: motor height 
    + `p[3]`/`p[4]`: two byte color format (RGB565)
  - Test Cases: 
    + One Pixel
    + Multiple Pixels
* Reading: `RE` is the full command to send
  - The returned information will be in the same format as the writing command 
    + `R`,followed by a list of pixels to update, `E`

### Websockets

Updates to the database from hardware input are made through consistent reading from the serial port through background threading. Updates to the app/visualization, are made through web sockets, specifically using Flask's Socket IO. 

## Interface Visualization

## Development/Debugging 

### Running the App

Once you clone this repo or download the files: 
- in Terminal, cd into the app/backend folder
- run `python main.py`
- go to `localhost:5000` to access app

### Debugging
- Make sure to have an Arduino connected to the computer.
  + If you do have an Arduino connected but are getting an error that says `No such file or directory: '/dev/cu.usbmodem...'`:
    - in `serialcomm.py`, change the serial route to the route to your Arduino which can be found using the Arduino IDE
- Make sure to have flask installed on your computer. 

### Frontend 

If any changes to the frontend are made:
- in Terminal, cd into the app/frontend folder
- run `npm run build`

