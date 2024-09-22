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