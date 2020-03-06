## Setup ROS on the Pi

### Install ROS Melodic
1. Follow the install instructions found [here](http://wiki.ros.org/melodic/Installation/Ubuntu).
   - Follow installation instructions 1.2 - 1.7
   - Install the ROS-Base configuration

Reference: [Ros Melodic Morenia](https://http://wiki.ros.org/melodic#Platforms)

### Setup ROS Workspace
1. Create workspace directory
2. Enter workspace directory
3. Create `src` directory
4. Run the command:
```
$ catkin_make
```

### I2C Through ROS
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

### Troubleshooting
If error when first running `catkin_make`:
```
CMake Error at /opt/ros/melodic/share/catkin/cmake/assert.cmake:20 (message):
  

  Assertion failed: file '/usr/lib/arm-linux-gnueabihf/librt.so' does not
  exist.  Message: RT Library
```
1. Go to `cd /opt/ros/melodic/share/catkin/cmake/tools/rt.cmake`
2. Find:
```
if(NOT (APPLE OR WIN32 OR MINGW OR ANDROID)) 
```
3. Change to: 
```
if(NOT (APPLE OR WIN32 OR MINGW OR ANDROID OR UNIX))
```

Reference: [Catkin_make failure](https://github.com/ros-drivers/usb_cam/issues/89)