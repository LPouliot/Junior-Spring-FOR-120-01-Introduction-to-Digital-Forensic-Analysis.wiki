# USB Write-blocker

This Lab is a group project, where each group has two students. This lab is about how to use USB writeBlocker.

## Notes:

1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas.
1. Make sure to always report the image verification results.

# Overview:

Two scenarios out of many where a USB write-blocker would be useful, one is to forensically acquire a USB and the other could be if an unknown USB was found in a parking lot and you need to investigate it, then the Guardonix USB Write-blocker is can aid you in this.

Note that each write Blocker, a hardware or software write blocker, will have its own configuration. Therefore, you will have to use the Writeblocker guideline for the best practices. However, in all cases, we want to make sure that the evidence drive will be mounted as read-only.

## Part #1: Installation of the Guardonix Driver

The first step is to download the driver. Go to the [guardonix.com](http://guardonix.com/) website as shown in the figure below.

![image](https://github.com/user-attachments/assets/1dd2140d-4fd3-4e80-b88f-b160e936008c)


Go to the download section of the [guardonix.com/download](http://guardonix.com/download) website as shown in the figure below. Enter the serial number of the device, which is printed on the back of your Guardionx write-blocker.

![image](https://github.com/user-attachments/assets/65db6625-6e7c-4635-b92d-91d863f2195c)


Install the driver.

![image](https://github.com/user-attachments/assets/872f135a-c4b7-444c-96df-f21e707fd2ee)

The Guardionx Control Panel will appear. If an update message pops up, update the software and restart your machine. 

![image](https://github.com/user-attachments/assets/628d5d2f-3db2-43c3-8265-391589323d42)

Make sure that on the Guardonix Control Panel, the power button is turned off and the File System Mounting option is unchecked.

![image](https://github.com/user-attachments/assets/36c141c8-a8e4-4894-9b57-3b426f6775c8)

 If the File System Mounting option is inactivated, make sure to install the updates.

1. Open Disk Management 
1. Plugin the USB write-blocker, at this step, do not attach the USB
* *  Recommend plugging the writeblocker in to the USB 3.0 slot for faster speeds when imaging later
1. Cancel the disk initialization if you were prompted, as seen in the figure below

![image](https://github.com/user-attachments/assets/2b023075-fbf7-45b9-b135-b82d317d2404)

You should now see another Disk attached to your system. This is the Guardonix driver that will prevent the evidence drive from being connected or mounted by the Windows kernel.

![image](https://github.com/user-attachments/assets/8b26554f-a17b-4245-853e-ed7f56dddd90)


If your Guardonix control panel has its green light on, then make sure you click the button to power it off. This button is used to provide power to the USB source and to mount/unmount the USB. So, in other words, make sure no power is on now, especially before connecting the USB.

Now physically connect the USB drive and then turn on the power button again. 

Two things you will notice:
* The green light on the Guardonix USB write-blocker is on
* You will find another Disk on Disk Management as seen in the figure below

![image](https://github.com/user-attachments/assets/4d9b2037-88e7-4ae8-8be3-42dccb3448eb)

![image](https://github.com/user-attachments/assets/c63a8121-024e-43c7-a9f0-179fd6edd84e)

## Part #2: Acquisition of USB disk, E01 image

 Now it is time to acquire the USB. Start your FTK Imager and then go to the File menu and Create Disk Image as seen in the figure below

![image](https://github.com/user-attachments/assets/d499369a-3839-4860-9615-e4eac25d60e2)

 In this lab, we want to do a physical disk acquisition so make sure you select the Physical Drive and then on the next screen as seen in the figure below. Make sure you select the disk that has around 30GB which is for the USB disk. Do not select the one that has DEEPSPAR in its name, since that is actually the Guardonix Write-blocker.


![image](https://github.com/user-attachments/assets/10403e84-fc85-4d2c-98f5-5b7f2c262f46)

![image](https://github.com/user-attachments/assets/c1dfce15-e4cb-4d28-a5b6-c7090fc6ae02)

![image](https://github.com/user-attachments/assets/edc8ccf7-d589-421a-a6eb-9ef3459b2dc4)


Create an E01 image, and set the fragmentation size to 0. This will prevent multiple files from being created for the image.


![image](https://github.com/user-attachments/assets/a41b35e6-8abe-4603-bd27-23c10917b05f)

Turn off the Guardonix and then remove the USB.

## Part #3 – Acquisition Sheet

Use the given CoC sheet on Canvas to fill in all the acquisition details and pass it over to your project partner.

Now share the acquired image with your project partner.

## Part #4 – Cross-Validation 

Your project partner is required to do the same steps found in parts 1, 2, and 3. Then you are both required to validate the acquired forensic image, by loading your project partner’s image and making sure the details on the sheet that was passed to you with the forensic image are actually the same. In other words, you are required to acquire the USB drive that was given to your partner and then compare the hash that you got with the hash in your partner report.

## Task #5 – Reflect on what you learned in this lab































