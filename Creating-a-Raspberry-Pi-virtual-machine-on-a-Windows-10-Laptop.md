Welcome to the saltcoats-dash wiki!

# Creating a dashboard on a Raspberry Pi

## Things you need
* Download a virtual machine [Oracle VM VirtualBox](https://download.virtualbox.org/virtualbox/6.0.24/VirtualBox-6.0.24-139119-Win.exe)
* Download the [Raspberry Pi .iso file](https://downloads.raspberrypi.org/rpd_x86/images/rpd_x86-2020-12-11/2020-12-11-raspios-buster-i386.iso)

## Instructions
### Download the Oracle Virtual Machine and open the Virtual Box Manager

In the Manager select 'New' and create your virtual machine (VM) with the following settings
1. Give it a name like 'Raspbian'
2. Select Linux which is the code the Operating System is written in
3. Select the OS as Ubuntu 32 bit which is the environment that the Raspbian OS will operate
4. You will need to give the VM so working memory. 
Memory Size: 1024mb (1gb)
5. You will need to create a virtual hard disk for it to save files. Use the following settings
> 1. Create a virtual hard disk </n>
> 2. Set it to 'Dynamic' or VDI
> 3. Allow 8gb Hard Drive

### Install Raspberry Pi Raspbian OS in the Virtual Machine
1. Download the Raspberry PI OS and save the .iso file to a location easy to find
2. Go back to the VM manager and start the Virtual Machine you have created using 'Normal Start'
3. Either when prompted navigate to the folder where the .iso file or use the menu selection 'Devices > Optical Drives > Choose Disk Image' then navigate to the .iso file and click open
4. You may need to reset the machine from the 'Machine' menu

### Troubleshooting
**The OS won't install on the virtual machine** Check that virtualisation is enabled on the host computer BIOS following these steps https://techsupportwhale.com/not-in-a-hypervisor-partition/


### What it should look like


_Updated by Ally McAlpine 31/12/2020 14:05_




