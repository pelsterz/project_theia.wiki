###### Test I2C Connection
1. Wire the Raspberry Pi to the Arduino UNO
```
RPI               Arduino (Uno/Duemillanove)
--------------------------------------------
GPIO 0 (SDA) <--> Pin 4 (SDA)
GPIO 1 (SCL) <--> Pin 5 (SCL)
Ground       <--> Ground
```
2. Load test sketch onto Arduino found [here](archive/arduino_client_test/arduino_client_test.ino)
   - Sketch puts Arduino into slave mode
3. Create test script in Python found [here](archive/i2c_comms_test.py)
   - Script puts Raspberry Pi into master mode
4. Make Python script executable with the command:
```
$ chmod -x i2c_comms_test.py
```
5. Run the python script with the command:
```
$ sudo ./i2c_comms_test.py
```
6. Input a number to test the connection
   - Response will be seen in the terminal
   - Print statements can also be seen in the Arduino Monitor