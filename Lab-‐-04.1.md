# Forensic Image VMs

## Overview:

The lab consists of three tasks. The aim of the lab is to practice opening an image as a virtual machine and investigate the contents of an image using AIM.

## Notes:

1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas. 

# Task #1 – Image Mounting using Arsenal Image Mounter

Turn on Hyper-V (Control Panel > Programs > Turn Windows Feature On or Off). You will need to restart your computer.

![image](https://github.com/user-attachments/assets/0b613f9c-d713-41f9-b6fc-7da2a4368df6)

Mount the physical E01 image located [here](https://drive.google.com/file/d/1cj3x8h516jAi2ZkR0zzfteWIe3o5Fefb/view?usp=sharing) using Arsenal Image Mounter (mount as write-temporary).
* (Place into D drive in my specific folder)

![image](https://github.com/user-attachments/assets/2b02ad0c-8a9e-467e-a05d-4945acbde884)

Click the “Launch VM” button at the bottom.

Configure the settings as seen below, then click “OK”.

![image](https://github.com/user-attachments/assets/4b09581b-1fbc-434e-a281-33ba992ba764)

Place the disk in offline mode by clicking “Yes”.

![image](https://github.com/user-attachments/assets/8b28c49a-52d0-4b61-9427-868a5c27e86a)

Start the virtual machine by clicking the “Start” button.

![image](https://github.com/user-attachments/assets/52807ecc-ffa1-40ff-87bc-ceebd8aca7f7)

Login in with the username “.\jane” and the password “forensics”.

![image](https://github.com/user-attachments/assets/68603ba4-200e-4669-89ff-c614601700dd)


## Task #2 – Basic Information

Interact with the image as you would a normal computer and answer the following questions:


What version of the operating system is present?
* The version of the Windows 10 Pro is 22H2

![image](https://github.com/user-attachments/assets/f63daf46-2b2a-492d-a4c5-e196391ce86e)

How many mounted partitions are present?
* There are four mounted partitions on Disk 0 

![image](https://github.com/user-attachments/assets/909d681e-b6b2-4c53-87c3-14ff893a6db0)

How many animals are in the background?
* There are four otters! 

![image](https://github.com/user-attachments/assets/2272c765-47a9-4e25-85f0-4532b7c548df)


How many users are on this system, and what are their names?
* There are three users, Bob, Chance, and Jane

![image](https://github.com/user-attachments/assets/1b49a938-a29a-488e-8e30-00aebf8c3511)


What web browser was configured to be the default browser?
* Firefox is the default browser of this VM

![image](https://github.com/user-attachments/assets/4656f1d9-cdce-40d5-84d9-be6d5cff2c80)


## Task #3 – Preliminary Analysis

Interact with the image as you would a normal computer and answer the following questions:

What applications are pinned to the taskbar?
* The applications pinned are Microsoft Edge, File Explorer, Calculator, and GIMP 2.10.38

![image](https://github.com/user-attachments/assets/93ee7418-5b0a-4d59-82c3-a7ab227177bc)

What animal was the user researching using the default browser?
* The user was looking up the animal Racoon in the default browser 

![image](https://github.com/user-attachments/assets/d4709e76-6522-484e-9d87-4869652aef66)


What was the name of the file most recently opened by Notepad?
* The name of the file that was the most recently opened by Notepad would be “tree says hi”

![image](https://github.com/user-attachments/assets/e34e0f5f-54d5-4c28-9aa8-ff9e9a17650a)

How many pictures of ferrets are there?
* There are six pictures of ferrets 

Are there any hidden files on the system? If so, what are they?
* There is a hidden file in the E:\secret directory called “password” and a baby ferret picture titled “baby” 

![image](https://github.com/user-attachments/assets/54823269-61f4-4094-a93e-3998229b8c95)

## Task #4 – Reflect on what you learned in this lab

In this lab, I learned how to access images by generating VMS through the Arsenal Image Mounter tool. From there, I learned how to search for clues using file systems and settings on the VM to check search history, users, disk partitions, and hidden directories within volumes. 

## Extra Credit

Answer this question only using the image (you can open the answer to this question using your host) and provide a screenshot of the answer as well as how you found the answer: how old is Lake Champlain?
Lake Champlain is 450-480 million years old. This was found by copying the URL from the VM and pasting it into my host, as my host has internet access and can load the URL while the VM cannot. 

![image](https://github.com/user-attachments/assets/1d16183f-061c-4c9d-8f47-404416029dbf)
















