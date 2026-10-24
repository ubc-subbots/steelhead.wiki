This page acts as a starting point for new developers in order to guide them through the installation of the Ubuntu OS, as well as to help them understand some of the fundamentals of ROS2 and Gazebo. If you're on ROS2 foxy (Ubuntu 20.04) (deprecated), use the `software-start-here` repo instead.

# Ubuntu 26.04 Installation
ROS2 and our robot's repository work best on Linux, and for our development work, we will be using Ubuntu 26.04. Choose **ONE** of the options below (listed in descending preference) and follow their instructions.

> [!NOTE]
> ROS2 technically has support for MacOS and Windows, but native installation on those platforms is untested by our team, and everything else we use may not be as compatible. We **strongly** recommend using one of the options below. If you're up for the challenge, you can try installing everything natively on Mac/Windows, but be advised it will most likely be an uphill battle.

## Dual-booting (Windows and Intel Macs)
This option splits your storage device and installs Ubuntu alongside your native OS (Windows/Mac), such that you can switch between the two OS by rebooting. This is the tried and tested method and performs the best, but involves some manual work to partition your drive. You'll need a blank >4 GB storage USB stick, and preferably ~50 GB free storage on your computer.

Different brands of computers may encounter manufacturer-specific blocks; please refer to the documentation relevant to your machine for solutions. These are the general steps to take.
* [Windows Instructions](https://www.tecmint.com/install-ubuntu-alongside-with-windows-dual-boot/)
  * Use [Rufus](https://rufus.ie/) to format your USB into a bootable device
  * The BIOS can also be accessed by restarting using the Recovery options menu in Windows
 
* Intel Mac Instructions
  * Linux dual-boot on Mac is **strictly** limited to Intel Macs, and is less reliable than dual-booting on Windows devices. Docker or virtual machine might be easier.
  * The steps highly depend on your Mac model. Research is needed.
  * Example: [T2 Linux](https://wiki.t2linux.org/)
  
## WSL (Windows only)
This option has historically had mixed results, with some actively developing on it and some not being able to install it, but it is the least invasive and the easiest to install. Essentially, you're natively emulating the Ubuntu OS on your Windows. Follow the link below and install Ubuntu 26.04.

[Tutorial for Windows Subsystem for Linux (WSL) 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

## Virtual Machine
This option is popular with ARM Mac users (Mac devices with M-series chips instead of Intel chips). A virtual machine is where an OS emulated  another operating system within software, in our case, Ubuntu 26.04. 

For Mac, [UTM](https://xanzhu.com/blog/install-ubuntu-utm-apple-silicon) is generally recommended for speed. Running virtual machine on Windows should work fine but hasn't been explored since it has WSL and dual-boot options.

## Docker
Another option is Docker, which is like a lightweight virtual machine. It should theoretically support all OS, but only Linux is tested. It is the best approach if you already daily-drive another Linux distro and don't want to install Ubuntu just to do Subbots work. It can be a good alternative to UTM on ARM Macs, especially if your RAM is limited. Some research and debugging will be needed, work with Fei on that.

### Fei's setup on OpenSUSE Tumbleweed
```
# Download latest image
docker pull ghcr.io/ubc-subbots/steelhead-sbc:latest

# Fix X11 Authorization
xhost +local:root

# Run docker image
docker run  -it --network=host --env DISPLAY=127.0.0.1:11.0  --privileged --volume="$HOME/.Xauthority:/root/.Xauthority:rw" -v /tmp/.X11-unix:/tmp/.X11-unix --device=/dev:/dev --name ubc_subbots -e DISPLAY=$DISPLAY -h $HOSTNAME ghcr.io/ubc-subbots/steelhead-sbc:latest

# Run the following inside the Docker image: builds the environment and test gazebo launch to confirm X11 forwarding is working
colcon build
source install/setup.bash
ros2 launch steelhead_bringup barebones_gazebo_launch.py
```

# Steps to Follow in Ubuntu
Congrats! You're in Linux. Hopefully that wasn't too hard, and you didn't have to wipe your drive along the way. Your main interaction with the operating system is through the terminal.

## Git command line tools 
If Git isn't already installed (check with `git`), follow the steps [here.](https://linuxconfig.org/how-to-install-and-configure-git-on-ubuntu-26-04)

## ROS2 Installation
When following the installation steps in the link after this sentence, make sure to install the optional development tools and to download the recommended desktop version. There is no need to install additional RMW implementations. Follow the tutorial [here](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html).

## Gazebo Installation 
Gazebo is a simulation environment which we will be using to test our robot's computer vision and control algorithms. Install it via:

```
sudo apt-get install ros-lyrical-ros-gz
```

# ROS2 Index
The [ROS2 Index](https://docs.ros.org/en/lyrical/index.html) is the main source of information about the framework. To get a solid understanding of ROS2 concepts, follow along the beginner first steps [here](https://docs.ros.org/en/lyrical/First-Steps.html), especially the part about turtlesim. Try making the turtle move in a sinusoidal motion and show a lead!

# Next Steps
Now that your environment is set up and you (hopefully) have a decent grasp of ROS2 concepts, proceed to the [steelhead repository](https://github.com/ubc-subbots/steelhead) and follow the steps in its README.
