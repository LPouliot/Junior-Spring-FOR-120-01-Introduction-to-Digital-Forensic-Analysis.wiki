# Creating Virtual Hard Disks

## [Google Docs](https://docs.google.com/document/d/1Y6s6UPPaYMg2dvWp18ZsX3aa7acyyoaE8ao-Z7uX798/edit?tab=t.0)

## Overview:

The lab consists of four tasks. The objective of the lab is to create virtual hard disks to simulate real hard disks. Using VHDs is much easier than real hard disks for our labs, so we will be using the virtual hard disks as an evidence drive or storage device.


## Notes:
1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas. 


## Required Tools: 
* Disk Management utility in Windows
* *The VHD that you create in this lab will be used in next labs as well, so remember their path, so you do not repeat these steps again.


## Task #1 – Creating an NTFS Virtual Hard Disk (VHD) - Evidence #1

Create a virtual hard disk as follows:
* The VHD size is 100 MB
* Call the volume as follows: YourLastName_evidence1
* Format the VHD into an NTFS file system
* Add some files to your VHD: images, documents, and PDFs

Steps:
> 
> Create and format hard disk partitions
>
> Action
>
> Create VHD 

![image](https://github.com/user-attachments/assets/c3a130de-b4df-4a97-b1c7-2ff21ab59d4b)

> Click Disk 
>
> Right Click 
>
> Initialize Disk

![image](https://github.com/user-attachments/assets/674febce-0b30-4eba-b1a2-a2b564b8ee50)

> Click on the unallocated space so the lines show up 
>
> New simple volume 

![image](https://github.com/user-attachments/assets/93413c74-58fc-4775-b6ae-d09f6bed8ef3)

> Ensure everything is correct 

![image](https://github.com/user-attachments/assets/5ccaeb5f-877c-4243-b323-b53d48fdce04)

> Add some files to your VHD: images, documents, and PDFs

> Click downloads from Internet Explorer and drop them into a separate Internet Explorer into the drive below 
>
> Click on the storage 
>
> Click on the file icon with the up arrow 

![image](https://github.com/user-attachments/assets/9c007c73-a639-4e32-bc7a-b222855b6b80)

![image](https://github.com/user-attachments/assets/3f0fbad0-202d-41f4-85cc-a80b49dc965f)


## Task #2 – Detaching a VHD 

Detach the VHD that you have created in task #1

> Select Disk 
>
> Detach VHD 
>
> OK

(It Still exits, but to add files it needs to be attached again)

![image](https://github.com/user-attachments/assets/07ad87ca-2c0c-439e-a0be-e199dc664412)


## Task #3 – Creating a Virtual Hard Disk (VHD) with two volumes  - Evidence #2

Create a virtual hard disk as follows:
* The VHD size is 200 MB and call it YourLastName_evidence2
* Initialize the disk and add a new NTFS volume (100 MB). Call the volume as follows: YourLastName_volume1
* Add a second volume with a FAT32 file system. Call the volume as follows: YourLastName_volume2
* Add different files to your two volumes images, documents, and PDFs


Steps:
> 
> Create and format hard disk partitions
>
> Action
>
> Create VHD 

![image](https://github.com/user-attachments/assets/24a0b4ee-a4de-49b1-9a0d-790cf43176de)

> Click Disk 
>
> Right Click 
>
> Initialize Disk

![image](https://github.com/user-attachments/assets/6c8bacc3-ee04-400f-8f45-f548e2cfa5cd)

> Specifying volume size 

![image](https://github.com/user-attachments/assets/f08eac0b-8b24-4f84-bc0f-ffd1e4291d92)

> Changing disk name and format 

![image](https://github.com/user-attachments/assets/16a250b0-1301-426a-af6e-2e2f30d2563b)

> New Simple Volume 
>
> Changing disk name and format 

![image](https://github.com/user-attachments/assets/34e931e5-f6b6-4dc9-8476-7fd8e45b0f10)

> Now there are two disks, one with NTFS and the other with FAT32

![image](https://github.com/user-attachments/assets/d37407df-eadd-4d84-bbd4-6d42651fda13)

> Drag and drop new files into both E and F storages 
>
> Click on the storage 
>
> Click on the file icon with the up arrow 

![image](https://github.com/user-attachments/assets/668cf8f4-ee6a-4c87-9828-13f0b886b5bf)

![image](https://github.com/user-attachments/assets/12f5819b-9cbb-44bd-a5f5-74ba3949dd33)


## Task #4 – Attach a VHD

Attach the VHD that you have created in task #1

> Action 
>
> Attach VHD

![image](https://github.com/user-attachments/assets/c720e9f0-5097-441d-9b05-f331def1620c)

How many disks are in your system?
* There are now fours disks, Disk 0 which as storage C, Disk 1 which has storage D, Disk 2 which has storage G, and lastly Disk 3, which has storage E and F. 

Detach the two VHDs that you have created

> Click Disk 
>
> Right Click 
>
> Initialize Disk
>
> RIP (not really they are still there)


## Task #5 – Reflect on what you have learned in this lab

In this lab, I learned how to create a new VHD and one with different file systems. I also learned how to drag and drop files, photos, and PDFs into the new VHD systems. The lab also taught me how to detach and attach created VHDs and that they are not deleted when detached. 

