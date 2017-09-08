# Demo setup for the IstiABot

## Using the previous part of this tutorial

You need to install and setup Lubuntu, the CAN bus, github, ROS. This has to be done according to the previous part of this tutorial.

## Specific downloads

### RosBridge

You need to install rosbridge for the distance communication between the robot and a PC or smartphone. To do that:
```cmd
$ sudo apt-get install ros-kinetic-rosbridge-server
```

### gitHub Repositories

In the catkin_ws folder (ROS installation), you need to clone the following repositories from github:
- robotpeak/rplidar_ros
- IstiaMecatroniqueClub/ibot_can_interface
- IstiaMecatroniqueClub/IbotSlam
- IstiaMecatroniqueClub/ibot_launch

### The Web interface

You need to install apache2 for the distance control and visualization over a webbrowser. To do that:
```cmd
$ sudo apt-get install apache2
```

Then clone the repository IstiaMecatroniqueClub/ibot_html, and replace the /vat/www/html folder of the rapsberry by the one in the repository. Note that you can change the name of the robot in the index.hml file.


