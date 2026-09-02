# Installation Guide
This repository will act as a starting point for new developers in order to guide them through the installation of the Ubuntu OS, as well as to help them understand some of the fundamentals of ROS2 and Gazebo.

# Ubuntu 26.04 Installation Guide
ROS2 and our robot's repository work best on Linux, and for our development work, we will be using Ubuntu 26.04. Choose **ONE** of the options below (listed in descending preference) and follow their instructions (or just use AI...)

## Foreword for MacOS and Windows Native Installation
ROS2 technically has support for MacOS and Windows, but native installation on those platforms is untested by our team, and everything else we use may not be as compatible. We **strongly** recommend using one of the options below if you are able to. If you're up for the challenge, you can try installing everything natively on Mac/Windows, but be advised it will most likely be an uphill battle.

## WSL (Windows only)
This option has historically had mixed results, with some actively developing on it and some not being able to install it, but it is the least invasive and the easiest to install. Essentially, you're natively emulating the Ubuntu OS on your Windows. Follow the link below and install Ubuntu 26.04.

[Tutorial for Windows Subsystem for Linux (WSL) 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

## Dual-booting (Windows and Intel Macs)
This option splits your storage device and installs Ubuntu alongside your native OS (Windows, Mac), such that you'll be able to switch between them freely. This is the tried and tested method, but involves some manual work to partition your drive. You'll need a blank >4 GB storage USB stick, and preferably ~50 GB free storage on your computer.

Different brands of computers may encounter manufacturer-specific blocks; please refer to the documentation relevant to your machine for solutions. These are the general steps to take.
* [Windows Instructions](https://www.tecmint.com/install-ubuntu-alongside-with-windows-dual-boot/)
  * Use [Rufus](https://rufus.ie/) to format your USB into a bootable device
  * The BIOS can also be accessed by restarting using the Recovery options menu in Windows
 
* [Intel Mac Instructions](https://www.maketecheasier.com/install-dual-boot-ubuntu-mac/)
  
## Virtual Machine
This option is popular with ARM Mac users (the M series of Macs, if you bought your Mac semi-recently, it's an ARM Mac). A virtual machine is where you essentially force your computer to emulate the mechanics of another operating system within software, in our case, Ubuntu 26.04. 

For Mac, [UTM](https://xanzhu.com/blog/install-ubuntu-utm-apple-silicon) is generally recommended for speed. A Windows virtual machine hasn't been explored since it has WSL, which runs a lot faster.

## Docker
Another option is using Docker for development. This is generally not recommended as it does not support Gazebo, so you won't be able to access our simulation. We upload the Docker version on big changes. Ask Fei if you want to try this one out.

# Steps to Follow in Ubuntu
Congrats! You're in Linux. Hopefully that wasn't too hard, and you didn't have to wipe your drive along the way. Your main interaction with the operating system is through the terminal. Generally, in Subbots documentation and in documentation in general, text denoted `like this` or 
```
like this
``` 
means you should put it in your terminal to run it.

## Git command line tools 
If Git isn't already installed (check with `git`), follow the steps [here.](https://linuxconfig.org/how-to-install-and-configure-git-on-ubuntu-26-04)

## ROS2 Installation
When following the installation steps in the link after this sentence, make sure to install the optional development tools and to download the recommended desktop version. There is no need to install additional RMW implementations. Follow the tutorial [here](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html).

## Gazebo Installation 
Gazebo is a simulation environment which we will be using to test our robot's computer vision and control algorithms. Install it via:

```
sudo apt-get install ros-lyrical-ros-gz
```

## IDE
VSCode or one of its derivatives (e.g. Cursor) is generally recommended for development. You can install it on Ubuntu by following [these instructions](https://code.visualstudio.com/docs/setup/linux). 

# ROS2 Index
The [ROS2 Index](https://docs.ros.org/en/lyrical/index.html) is the main source of information about the framework. To get a solid understanding of ROS2 concepts, follow along the beginner first steps [here](https://docs.ros.org/en/lyrical/First-Steps.html), especially the part about turtlesim. Try making the turtle move in a sinusoidal motion and show a lead!

# Next Steps
Now that your environment is set up and you (hopefully) have a decent grasp of ROS2 concepts, proceed to the [steelhead repository](https://github.com/ubc-subbots/steelhead) and follow the steps in its README.
