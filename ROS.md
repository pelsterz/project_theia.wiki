## Setup ROS on the Pi

###### Install ROS Melodic
1. Follow the install instructions found [here](http://wiki.ros.org/melodic/Installation/Ubuntu).
   - Follow installation instructions 1.2 - 1.7
   - Install the ROS-Base configuration

Reference: [Ros Melodic Morenia](https://http://wiki.ros.org/melodic#Platforms)

###### Setup ROS Workspace
1. Create workspace directory
2. Enter workspace directory
3. Create `src` directory
4. Run the command:
```
$ catkin_make
```

###### I2C Through ROS
1. Download repository
2. Run `catkin_make`
3. Install the [arduino_client](/archive/arduino_client/arduino_client.iso) on the UNO
4. Install smbus2 with:
```
$ pip install smbus2
```
   - Install pip if needed
5. Run ROS with:
```
roslaunch i2c_communication i2c_communication.launch
```