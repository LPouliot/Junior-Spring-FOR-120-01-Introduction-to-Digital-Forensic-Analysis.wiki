# Physical vs Logical Image

## Overview:

The lab consists of four tasks. The tasks will teach you the difference between physical and logical forensic images. The tasks will also teach you the correct steps for acquiring a physical or logical image using FTK Imager.


## Notes:

You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.

A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 

Submission rules: please submit all answers to canvas. 
Make sure to always report the image verification results.



## Required Tools: FTK Imager

** The images created in this lab will be used in later assignments, so please remember where they are stored so you do not repeat the steps again. 


***

## Task #1 – Creating a physical forensic images

Attach the VHD files that were created in the first lab

![image](https://github.com/user-attachments/assets/8d206e44-4df0-4759-ab18-63edd0d003b6)

Create an E01 physical image of evidence #1 VHD

> File 
> 
> Create Disk Image 

![image](https://github.com/user-attachments/assets/2b9d1479-2036-4d04-a302-887215b57765)

![image](https://github.com/user-attachments/assets/cfb0f0a9-9435-46ee-bd5b-a12f92f0cfbb)

> Finish 
>
> Add

![image](https://github.com/user-attachments/assets/d9711dd5-a80d-4d27-a773-7b4c1c069454)

![image](https://github.com/user-attachments/assets/004533e8-110c-418f-81d7-5aca90fe3297)

> Finish 
>
> Start

![image](https://github.com/user-attachments/assets/674c346b-da42-4acc-8022-77c9e31501bd)

While you are going through the imaging steps, what are the available disks and their info in your system?
* The available volumes are two already existing drives along with the two VHDs I created for the first lab, those being Physical drives 2 and 3. Since physical images can copy everything from the hard drive, it can select any full VHD that is available. 

![image](https://github.com/user-attachments/assets/a0dda627-e18e-484b-8ebf-844011ec6ac2)

## Task #2 – Creating logical forensic images

Create an E01 logical image of the second volume of evidence #2 VHD

![image](https://github.com/user-attachments/assets/f0e969ee-e27e-4848-9924-3d2522e1453a)

![image](https://github.com/user-attachments/assets/1f103eea-5b37-42ac-948a-4109b4c1b807)

> Finish
>
> Add

![image](https://github.com/user-attachments/assets/d9093943-29e5-484f-8764-cde8ccccd537)

![image](https://github.com/user-attachments/assets/00446930-f95b-4ac8-932c-95f951d9c51c)

> Finish
>
> Start

![image](https://github.com/user-attachments/assets/4b5e2ea1-be40-44b9-933f-d43e81781e38)


What are the available volumes and their info in your system?
* The available volumes are the ones I created, (E, F, and G) with Pou_Volume2 being the only FAT32 type while the rest are NTFS. Since logical images can select specific volumes, only one can be picked. 

![image](https://github.com/user-attachments/assets/eb20c486-5586-45bb-8da6-6c661a0d1f55)

## Task #3 – Comparing the images

Add the two created images (physical and logical) to FTK Imager

> File 
> 
> Add Evidence Item
> 
> Select Image file
> 
> source path 
>
> Storage D 
>
> Lily P 
>
> Pick Files NOT Text Documents

![image](https://github.com/user-attachments/assets/56ff5fc8-07b5-4c5a-a0e0-c6f15b4b355b)

Expand each of the images, and talk about the differences between them
* The physical image displays the entire hard drive, as it copies all zeros and ones. With the logical drive, it only grabs a certain volume of the drive. Because of this, the physical drive can access everything while the logical drive is only able to access a specific volume that was imaged. 

![image](https://github.com/user-attachments/assets/aaee027b-6a75-41cf-adb6-5789de954bc3)

What does the physical image allow you to see that you can not see in the logical image?
* In the physical image, I am allowed to look through the System Volume Information folder. Inside there is AadRecoveryPasswordDelte, ClientRecoveryPasswordRotation, and FveDecryptedVolumeFolder. For the logical drive, there is a lot more in the System Volume Information folder that can be found elsewhere in the Physical drive, but it is all unavailable to use.

![image](https://github.com/user-attachments/assets/f65087ad-1596-45be-bd10-49c66d7303a7)

What is the difference between unpartitioned space and unallocated (free) space?
* An unpartitioned space is an unformatted space that cannot hold data, but once it is wiped and clean, then data can be placed inside. With unallocated space, it is free space that does not hold any data at all, not even nonactive data. Physical images will include unpartitioned space while logical images will not. 


## Task #4 – Reflect on what you learned in this lab

I have learned how to create a logical and physical image with an E01 image type. I have also learned how to tell the difference between a physical and logical drive and what can or cannot be found on each type. I also recalled the difference between unpartitioned space and unallocated space. 

















