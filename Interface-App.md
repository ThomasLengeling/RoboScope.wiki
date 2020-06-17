The interface app is a digital, interactive representation of the physical table. The current key components are the data handling and communication with the table and the visualization, which will be expanded upon further. The technology stack being used is Flask backend, React frontend ([CRA](https://github.com/facebook/create-react-app#create-react-app--) boilerplate), and SQL database. You can find the repo of the app [here](https://github.com/ayeshaali/RoboScopeApp).

## Pixel Matrix Database

The following information is maintained in a SQLite database: 
![db img](https://github.com/ThomasLengeling/RoboScope/blob/master/Docs/imgs/sql%20db.png)

## Hardware Communication

### USB Serial

To communicate with the Teensy, we're using PySerial, a library that provides access to and support for serial connections. Based on the [PyDuino](https://github.com/lite-david/PyDuino) library, we have created our own serial processing format documented below:

[fill in with exact formatting/meaning of commands]
 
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

