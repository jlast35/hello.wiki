## How to Install Ubuntu on VMware Workstation 11

### Pre-requisites:
* Desktop computer hardware
* 2 GHz dual core or better 64-bit processor
* At least 200 GB free space on an available SSD or hard drive
* At least 8 GB RAM
* OS = Windows 10
* VMware Workstation 11 is already installed.  

### Getting an Ubuntu Installation ISO Image
* First, you will need to download an ISO image of the latest Ubuntu version.
  * You can find recent releases of Ubuntu here:  http://releases.ubuntu.com
    * Click on the link for the release whose ISO image you wish to download.
    * Click on the link for the "64-bit PC (AMD64) desktop image" version download.
    * Select the "Save File" radio button and click "OK"
    * Browse to a folder you would like to save the image in then click the "Save" button
      * You will need to remember where you saved this file later, so make note of it.

### Creating a New VM and Installing Ubuntu
* Launch VMware Workstation 11
* Click the "Create a New Virtual Machine" button
  * This will launch a "Welcome to the New Virtual Machine Wizard"
    * The default "Typical (recommended)" radio button should be selected
    * Click "Next"
    * Select the "Installer disc image file (iso):" radio button.
    * Click "Browse", then browse to the Ubuntu ISO image you downloaded earlier, then click "Open"
    * Click "Next"
    * Enter your name, the user name and password you would like to use, (you'll need to remember them later) then click "Next"
    * Enter a name for your VM and specify a drive location to install it to, then click "Next"
    * Enter the maximum disk size to use (you'll want at least 200 GB if you plan to do any serious development)
    * Select either to store the virtual disk as a single file or multiple files (doesn't matter much either way)
    * Click "Next"
    * Click "Customize Hardware..."
    * For Memory, adjust the slider to give your VM 4 GB (4096 MB) of memory.
    * For Processors, set the number of cores per processor = 2.
    * For Network Adapter, select "Bridged" and check "Replicate physical network configuration state"
    * For USB controller, select USB 3.0, and check all boxes.
    * For Display, if using multi-monitor display, specify the number of monitors and resolution.
    * Click "Close"
    * Click "Finish"
  * Your VM will start up, and the Ubuntu installer should now run. The installation should all be automatic.
  * If installation was successful, you should now be presented with a login prompt for your new Ubuntu VM.  
    * Your login password will be the same one you specified earlier during setup.

