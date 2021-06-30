# Setting up ROS melodic
## ROS on RPI
Installing ROS melodic is pretty easy if you follow the [wiki](http://wiki.ros.org/melodic/Installation/Ubuntu). The first step, configuring the Ubuntu repositories, can be done on a headless setup by editing the sources.list file. See the [Ubuntu documentation](https://help.ubuntu.com/community/Repositories/Ubuntu) for more information. Also, installing the ROS-Base version will suffice.

After installing ros we'll need to create a ROS workspace. Again, the ROS wiki has good [guide](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) on how to do this. Since we're not going to create other workspaces we can add this workspace to bashrc with `echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`. 

By using the previous command there is no need to type `source ~/catkin_ws/devel/setup.bash` each time we open a new terminal window.

## ROS on laptop
The installation proces is almost exactly the same as the installation on the RPI. The differences with the RPI installation are that you need to install the Dekstop-Full version and that you don't need to create a workspace.

# Installing RTABMAP
RTABMAP will be used for SLAM.

## RTABMAP on RPI
### freenect
Freenect is the driver for the Kinect. At the time of writing the apt version of freenect is outdated, so we'll be building freenect from source. 
```bash
sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev

git clone git://github.com/OpenKinect/libfreenect.git

cd libfreenect

mkdir build

cd build

cmake ..

make

sudo make install

sudo ldconfig /usr/local/lib64/
```
After building freenect from source we need to create a permission file so we can use the kinect as a normal user. This is done with `sudo nano /etc/udev/rules.d/51-kinect.rules` and entering the following in the empty file:
```
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02b0", MODE="0666"
# ATTR{product}=="Xbox NUI Audio"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02ad", MODE="0666"
# ATTR{product}=="Xbox NUI Camera"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02ae", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02c2", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02be", MODE="0666"
# ATTR{product}=="Xbox NUI Motor"
SUBSYSTEM=="usb", ATTR{idVendor}=="045e", ATTR{idProduct}=="02bf", MODE="0666"
```
We can test if freenect is working by entering `lsusb` in a new terminal window when the Kinect is connected to the RPI. You should see the Kinect listed.

*source: [freenect wiki](https://openkinect.org/wiki/Getting_Started#Ubuntu_Manual_Install)*

### freenect_stack
Thankfully, installing freenect_stack only requires one command: 
```bash
sudo apt install ros-melodic-freenect-stack
```
*source: [freenect_stack on the ROS wiki](http://wiki.ros.org/freenect_stack)*

### RTABMAP_ros
And so does RTAMAP_ros:
```bash
sudo apt install ros-melodic-rtabmap-ros
```
*source: [RTABMAP_ros on the ROS wiki](http://wiki.ros.org/rtabmap_ros)*

## RTABMAP on laptop
RTABMAP on our laptop will only be used to display stuff with rviz of rtabmap's version of rviz. Install with:
```bash
sudo apt install ros-melodic-rtabmap-ros
```
## Testing RTABMAP
Follow the [remote mapping tutorial](http://wiki.ros.org/rtabmap_ros/Tutorials/RemoteMapping).

# Installing depthimage_to_laserscan
To convert the depthimage from the kinect we'll use the package `depthimage_to_laserscan`.
Installing it also takes just one command:

```bash
sudo apt install ros-melodic-depthimage-to-laserscan
```
*source: [dethimage_to_laserscan on the ROS wiki](http://wiki.ros.org/depthimage_to_laserscan)*

# Installing rosserial_arduino
We'll be using an Arduino to control the motors of our robot. The communication between the RPI and the Arduino will be done with [rosserial_arduino](http://wiki.ros.org/rosserial_arduino). Install rosserial_arduino on the RPI with:
```bash
sudo apt install ros-melodic-rosserial-arduino
sudo apt install ros-melodic-rosserial
```
To install the library for the Arduino IDE we have two options:

 1. Use the library manager in the Arduino IDE. Search for rosserial and install version 0.7.9. (because at the time of writing version 0.9.1 will give an error when compiling)
 2. Let rosserial_arduino make the library by running `rosrun rosserial_arduino make_libraries.py` on the RPI. This creates the folder `ros_lib` in your home directory. You need to copy this folder to the libraries folder of the arduino IDE. Follow the tutorial on the [rosserial ros wiki](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup) for more details. 

We can test if rosserial_arduino is working by following the [Hello World example](http://wiki.ros.org/rosserial_arduino/Tutorials/Hello%20World). 

  * **NB:** To run rosserial_arduino we use the command `rosrun rosserial_python serial_node.py /dev/ttyACM0`. The `/dev/ttyACM0` part may be different on your setup. Run `dmesg` in a terminal window while the arduino is connected to the RPI.

*source: [rosserial_arduino on the ROS wiki](http://wiki.ros.org/rosserial_arduino)*

# Installing teleop_twist_keyboard
This package will give us the ability to move our robot with our keyboard.

```bash
sudo apt install ros-melodic-
``` 
*source: [teleop_twist_keyboard on the ROS wiki](http://wiki.ros.org/teleop_twist_keyboard)*

# Installing the navigation stack
The navigation stack consist of several (20+) packages required for making a robot move through the environment. Luckily for us we can install all of the packages with one command.

```bash
sudo apt install ros-melodic-navigation
```
*source: [navigation on the ROS wiki](http://wiki.ros.org/navigation?distro=melodic)*