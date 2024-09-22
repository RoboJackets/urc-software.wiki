This page contains instructions for setting up your environment to run our software. First things first, you **must** install Ubuntu 22.04. There are a few options depending on your host system's operating system and personal preference. If you already have Ubuntu installed in some capacity, skip to [Setting up the Codebase](#setting-up-the-codebase).

# Installing Ubuntu 22.04

## Dual boot alongside Windows 10/11

This is the best long-term solution for running software based on ROS. It requires a _bit_ of bravery, but the pay-off is tremendous. Below are step-by-step instructions for safely installing Ubuntu 22.04 alongside your Windows installation.

### Prepare your machine

1. **Ensure your computer has space.**  
* On Windows, use Windows OS Search (Windows + S shortcut) to search up ("Create and format hard disk partitions"). Open this application.  
* Make sure that there is at least 100GB of "Unallocated" storage (or more if you wish).  
* If not, then right click on your Windows partition (typically named "OS(C:)") and click "Shrink Volume...". This will allow you to free up some space (preferably 102400 MB). Once this is done, you should have enough free space to dual boot.  
2. **Disable encryption features.** Some computers have security features that prevent your from installing Ubuntu. One such feature is **BitLocker**. Follow this article to disable it: https://www.asus.com/support/faq/1047461/. Please let us know if this link stops working.
3. **Access your computer's BIOS.** First, your need to figure out your computer's BIOS key. The best way to do this is to search "_Computer Model_ BIOS key" in Google. Make sure to replace _Computer Model_ with you're computer's model. Once you know the BIOS key, simply **restart your computer and repeatedly press the BIOS key during startup.**
4. **Disable Secure boot** Most computers have a setting in BIOS that will allow you to disable this feature, you just have to find it. For example, in ASUS computers, the setting is typically found in Advanced Settings -> Boot -> Secure Boot. You will probably have to look around a bit in BIOS to find the setting; just make sure to disable it and *save* your changes. 

### Create an Ubuntu boot drive

For this step, you will need a USB stick with at least 8 GB storage. Note that the **contents of the USB will be erased in the process.** 

1. **Download the Ubuntu 22.04 LTS ISO file.** The required ISO file can be downloaded by clicking [64-bit PC (AMD64) desktop image](https://releases.ubuntu.com/22.04/ubuntu-22.04.5-desktop-amd64.iso). If this link does not work, the official Ubuntu download site can be found [here](https://ubuntu.com/download?_gl=1*vlrx1c*_gcl_au*NjA5MzAzNjA2LjE3MjY2Njc3Njg.&_ga=2.199825902.193144153.1726667767-1659468362.1726667767).
2. **Flash the USB stick.** Follow [this](https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick) link to flash the USB with the downloaded ISO file. These instructions should work for both WIndows and MacOS.

Great! You now have a Ubuntu boot stick that is ready to use.

### Install Ubuntu alongside Windows 10/11

### Connect to `eduroam` on Ubuntu

Congratulations! You have now dual booted Ubuntu 22.04 and Windows. Let's get Ubuntu connected to `eduroam`. First, click the top-right corner of Ubuntu. You should see "Wifi" in the dropdown.


# Setting up the Codebase

Follow these steps to setup ROS and our codebase correctly on your new system.  

```bash
sudo apt install software-properties-common
```
```bash
sudo add-apt-repository universe
```
```bash
sudo apt update && sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
```bash
sudo apt update
```
```bash
sudo apt upgrade
```
```bash
sudo apt install ros-humble-desktop-full
```

## Install Colcon
   
```bash
sudo apt install python3-colcon-common-extensions
```

## bashrc Setup

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```
```bash
echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc
```
```bash
echo "source /usr/share/gazebo/setup.sh" >> ~/.bashrc
```
```bash
source ~/.bashrc
```

## Create URC environment 

```bash
cd <path to where you want to keep the project>
```
```bash
mkdir urc && cd urc
```
Both the rover and the drone projects will live in the `/urc` directory. The install process for both projects is very similar and detailed below. 

---
## Rover
### 1. Create rover colcon environment

```bash
mkdir -p rover-colcon/src
```

### 2. Clone the rover repository into the rover-colcon environment
```bash
cd rover-colcon
git clone https://github.com/RoboJackets/urc-software.git src --recursive
```

### 3. Install and run rosdep
 Make sure to call the `rosdep install` command from the colcon workspace directory (`/rover-colcon`)!
```bash
sudo apt install python3-rosdep
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```
### 4. Build your rover workspace
Any time you call `colcon build`, make sure you are in the colcon directory (`/rover-colcon`)!
```bash
colcon build --symlink-install
```

### 5. Source the rover environment

```bash
. install/setup.bash
```

---
## Recap
You should now have a file structure that looks like 
```
 urc
 └── rover-colcon
     ├── build
     ├── install
     ├── log
     └── src
         └── urc-software
```

## Bonus Steps (not required). 
* Install terminator (`sudo apt install terminator`).  
  * Right click the terminator terminal -> Preferences -> Keybindings for some cool new keybindings! Make sure to take advantage of split_horizontal and split_vertical for having multiple terminals in one screen easily.  
* Install NeoVim (https://github.com/neovim/neovim/blob/master/INSTALL.md) and afterwards, install AstroNVim (https://docs.astronvim.com/). Watch some tutorials on NeoVim to learn how to view and edit your code very quickly!
* Edit your `~/.bashrc` file (`vim ~/.bashrc` or open it in another editor). This script is automatically run whenever you open a new terminal. You can add aliases for commands, source repositories automatically, or anything else you want!
