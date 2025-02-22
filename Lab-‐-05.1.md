# Forensic Boot Media

## Overview:

The lab consists of five tasks. The lab's objective is to walk you through the steps required to create a forensic boot media.

https://docs.google.com/document/d/16F2GEPZ6X8qIoC1UZdTQd4iopxvfOpXrGnWN_6n8aVc/edit?usp=sharing 

## Notes:
1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any action used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all challenge answers to Canvas. 
1. Note that this is a group project. 

In this lab, we will create a bootable USB drive for digital evidence acquisition with the Windows Forensics Environment (WinFE). Windows will be used as the OS on the USB drive and we will use the free tool Rufus to install WinFE on the USB drive.

You will be given an external hard drive to install WinFE on it and a premade ISO, and a USB to use as evidence. If you want to try building your own ISO of WinFE, [here are the build instructions](https://drive.google.com/file/d/1MFZ0LR9V5ThTZuPrYkXCCfS9gFdaPvvr/view?usp=sharing).

Part #1: Create evidence drive

Before moving on, we need to create an evidence disk, which will be done using the smaller (in storage size) USB. If you already have a pre-made evidence drive, skip to step 8. 

## Plug in your USB
1. Open Disk Management 
1. Delete any existing partitions (Right-click, Delete volume…)
1. Create a new NTFS partition
1. Select a drive letter that is not used on your system
1. Name the created volume “evidence”
1. Add a picture file and a PDF to the new volume

**Plug in Drive > FTK Imager > Add Evidence Item > Physical Drive (for us it was disk 2) > verify drive/image**

![image](https://github.com/user-attachments/assets/df84ba44-c77f-40e8-ad16-67f326e02173)

Answer the following questions:
* What is the disk number assigned to the USB? (PhysicalDrive#)
> Physical Drive 2 
* What is the SHA1 hash of the evidence disk? Hint: how do we verify images in FTK Imager?
> 49e74a17570727a61ava32422b12f68d2414

![image](https://github.com/user-attachments/assets/4aad2eb8-ff2f-48be-88bf-e6a5ae20d4f2)

Now that the evidence disk is ready, complete the steps in the next parts.

## Part #2: Create a Bootable USB Drive Using Rufus  

In this task, we will be creating a bootable USB. We will install WinFE on the external hard drive.

Download the [WinFE ISO](https://drive.google.com/file/d/1zZdB4aYr6nRt1GJ_y2JrrqnoSM5GPvTE/view?usp=sharing).

Download the latest version of [Rufus](https://rufus.ie/en/) or [Etcher](https://etcher.balena.io/) - only Rufus instructions are available.

Plug in your second given USB.
* plugging in the second drive we see that it contains one active partition  taking up 4.18 GB and 10.14 GB Unallocated space

![image](https://github.com/user-attachments/assets/fab8be4b-a4ee-472e-9866-39001c6aa0c9)

From Rufus, select your USB as the Device.


Change the “Boot selection” to the WinFE ISO using the “SELECT” button.


Change the Volume Label to “WinFE”

![image](https://github.com/user-attachments/assets/8c7a8492-af01-47ea-9471-4e2294479695)

With everything configured, press the “START” button and let Rufus create the bootable drive. Note: you may need to change the drive letter for it to appear correctly in File Explorer. You can do this using Disk Management.

![image](https://github.com/user-attachments/assets/accc6d4b-d09e-4eb3-a3fb-fdee7e4bbefa)

## Part #3: Modifying the Startup menu

Restart your host machine and log into the booting menu. In Ireland117 devices, you need to click on the F12 button upon starting your machine

Select the USB drive as your booting drive.

Save the changes and exit the menu to run the machine. Your machine now will boot into the WinFE environment.

## Part #4: Evidence Imaging

Once WinFE has booted, select the 64-bit version of the Windows Forensics Environment.

![image](https://github.com/user-attachments/assets/8956a61f-66a6-4238-8546-cf284bafe74e)

Select your language as “English - US” and accept the warning.

![image](https://github.com/user-attachments/assets/97627e69-1fee-411f-9676-8f6161ece484)

Make sure that all of the disks presented are set to Read-Only mode.


Mount Disk 1 (around 2TB) and allow read/write. This will mount your D: drive to store the image.

![image](https://github.com/user-attachments/assets/3b37c196-6c06-4a65-8bdd-d40aff10e3ee)

At the top, go to Disk Tools > Basic Disk Imager.


Accept the warning and enter your case information. Make sure that your image location is set to the D drive (go to This PC).

![image](https://github.com/user-attachments/assets/80a64902-ef4d-44e8-b6b6-66a17f7d1229)

Select your source disk (should be the DataTraveler USB) and press Start.

![image](https://github.com/user-attachments/assets/2fc672b6-c3c4-43da-b1cb-9b13d097668d)

![image](https://github.com/user-attachments/assets/a3abde13-4c30-4e35-b8f1-23c3cc0c4ad1)

Answer the following question before shutting down the boot media:

What other tools exist in WinFE and what do they do?
* More main tools that exist are the password tools, the ability to install drivers, a command prompt, network configuration, a file explorer and a registry editor.
* You can install updated drivers or install drivers for missing hardware to the system with the install drivers tool. The command prompt can allow you to run CLI commands for windows. a registry editor to make changes to system policies or installed applications. The password tools are said to be depreciated at the moment. The network configuration is for changing Ipv4/Ipv6 addresses. there is also a notepad editor.

![image](https://github.com/user-attachments/assets/971d90a9-9ce3-4dfa-be84-1c5e4b6939d0)

Once the imaging process has finished, shutdown the boot media (File > Shutdown).


Once the computer has been shut off, start the computer as normal. Keep both the external drive and the USB plugged in.


Open FTK Imager and add your newly-created image as evidence (should be on the D drive where you saved it).

![image](https://github.com/user-attachments/assets/4e9748e7-e6fa-48d9-afae-8fa44470201c)

![image](https://github.com/user-attachments/assets/6ce9f694-e3a3-4472-bb74-d755cda26963)

Answer the following questions about the image:

What is the SHA1 hash?
* The SHA1 Hash is 49e74a17570727a61aba32422b12f2f68d2414

What files were captured by the image?
* The image captured in the unpartitioned space a file called [unallocated space] which had two files inside it that were both named a string of numbers. There was also Backup and Primary GPT Header files and Backup and primary partition entry array. The last file is called protective MBR.

![image](https://github.com/user-attachments/assets/0d50ce72-8f73-4aaf-a706-9b79671e1e0b)

![image](https://github.com/user-attachments/assets/0b9d6ae6-c5e3-4fb7-82cd-7d8148be4fd8)

* There were files gathered from the unallocated space that were collected along with the unpartitioned space 

Does the hash of the image match the hash of the evidence disk?
* The has of the image matches the has of the evidence disk that was verified at the beginning of the lab. 


## Part #5: Reflection

In this lab we learned how to use a windows FE ISO, a boot program made for forensically imaging evidence. we Plugged in a USB that contained the program and a USB containing evidence. This lab allowed us to learn how to use the windows boot system to boot separate operating systems. The lab taught us how to examine the Fe ISOs capabilities such as Imaging drives, password tools, command prompt and a network configuration capability.




























