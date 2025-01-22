# Image Formats

### Overview:

The lab consists of four tasks. The objective of this lab is to learn how to acquire a digital forensic image of a disk drive. The lab tasks focus on creating forensic images of different types, including dd and E01 formats.


## Notes:
1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.

1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed.
 
1. Submission rules: please submit all answers to canvas. 

1. Make sure to always report the image verification results.

## Required Tools: 

FTK Imager

## IMPORTANT

Remember that VHD files are a virtual representation of Hard Disks, we use them to simulate a real hard disk drive. For testing purposes, it is easier to deal with VHDs than real disks.


*** 

## Task #1 – Attach the VHD files

Attach the VHD files that were created in the previous lab

> Open Create and format hard disk portions 
>
> Action
>
> Attach VHD

![image](https://github.com/user-attachments/assets/35b15b71-57fb-49fa-9758-3fe284c4c816)


## Task #2 – Acquire a dd image

* Please read all steps before starting the acquisition

* Use the FTK imager to create a dd forensic image from evidence #1 VHD.

* What are the available options that you can apply to a dd image?

* Make sure to submit the verification of the imaging, which means that the acquisition was done successfully without errors.
* Create another dd image from the evidence #1 VHD.

> Open FDK Imager 
>
> Run as Administrator 
>
> File 
>
> Create Disk Image (or the icon) 

![image](https://github.com/user-attachments/assets/853b6bdb-e11a-4f42-af66-27b6af888966)

![image](https://github.com/user-attachments/assets/10323837-c054-4320-8fc4-c6b999f94202)

![image](https://github.com/user-attachments/assets/d5127324-713a-4981-bf1c-c8dc8689ad9b)

Drive is this one from the VHD manager

![image](https://github.com/user-attachments/assets/5eb07182-fc4d-4816-ad3c-5e81b6829c50)

> Click Finish
>
> Ensure verify images after they are created is checked
>
> Click add 

![image](https://github.com/user-attachments/assets/ee90e0f9-a477-4059-bd66-0a6d54b68324)

Do not have to include items in the Evidence Item Information, will not show up in the image file, only the text file

![image](https://github.com/user-attachments/assets/054975c5-37ea-4e23-b76c-aebe9a9d0dfd)

> Don’t want the image to fragment, so keep it at 0
>
> Finish 

![image](https://github.com/user-attachments/assets/87e09cb0-fd3c-477e-8da9-c3d58abc9e18)

> Repeat the same action

![image](https://github.com/user-attachments/assets/6a13d832-aace-41cf-b92d-2c8c30d66329)

![image](https://github.com/user-attachments/assets/3cb74214-a0c4-4083-8370-129c95679f4c)

Drive Image Verify Results:


Lab2.1_1a

![image](https://github.com/user-attachments/assets/c5be9807-f595-4fdd-844f-109ca5eedb77)

Lab2.1_1b

![image](https://github.com/user-attachments/assets/cef2ccc7-667f-4b2a-81cf-1a5f9b9d26f6)

What are the available options that you can apply to a dd image?
>
> The fragment size is an available option that can be applied to a dd image. It can either be left as 0 or the default 1500 to avoid fragmenting the image. 


## Task #3 – Acquire an E01 image

* Please read all five steps before starting the acquisition

* Use the FTK imager to create an E01 forensic image from the FAT32 volume on evidence #2 VHD.

* What are the available options that you can apply to an E01 image before the acquisition?

* Use compression (recommend level 1)

* Make sure to submit the verification of the imaging, which means that the acquisition was done successfully without errors.

> File 
> 
> Create Disk Image (or the icon)

Physical is for full disk / Logic is more specific 

![image](https://github.com/user-attachments/assets/4148d170-0b1a-4fd4-905e-15350332f42b)

![image](https://github.com/user-attachments/assets/946687ef-383a-42c8-8a96-b96cc9d462b8)

> Select Add

![image](https://github.com/user-attachments/assets/cda4ae84-9efe-44a0-b980-0d56b87fc7a8)

![image](https://github.com/user-attachments/assets/5ae76325-b89a-4faa-97be-eefef4ed35e6)

![image](https://github.com/user-attachments/assets/412b6600-6359-495c-a7d6-e2c0e4e6869a)

> Repeat the steps 

![image](https://github.com/user-attachments/assets/c39bb9dc-7991-499e-b581-0e8bd1a53d01)

![image](https://github.com/user-attachments/assets/6f0973e8-daaf-4742-b7eb-776d8f470a0c)

Drive Image Verify Results:

Lab2.1-2a

![image](https://github.com/user-attachments/assets/525c8845-1a91-4f7b-ab42-a1597a4aa6b6)

Lab.2.1-2b

![image](https://github.com/user-attachments/assets/34c94738-02e5-4671-8154-39fdc4b875fe)


What are the available options that you can apply to an E01 image before the acquisition?
>
> The available option that can be applied to an E01 image is compression, where 0 is the slowest and 1 is the fastest. 

## Task #4 – Image Verification
* Download [HashMyFiles ](https://www.nirsoft.net/utils/hash_my_files.html)tool.
* Compare the hashes of the two dd images that you created in task #2, are they the same? Why or why not?
* Compare the hashes of the two E01 images that you created in task #3, are they the same? Why or why not?
* How can we verify if two E01 images are the same?

To bring back images:

> File > Add Evidence Item 
>
> (or this icon)
>
> Select Image file
>
> source path > Storage D > Lily P > Pick Files NOT Text Documents 

To check verification:

> Click on a file 
>
> file 
> 
> Verify Drive/Image

![image](https://github.com/user-attachments/assets/093c51a3-8512-4fb1-9e83-6a06fec8b1c5)


Compare the hashes of the two dd images that you created in task #2, are they the same? Why or why not?
> 


Compare the hashes of the two E01 images that you created in task #3, are they the same? Why or why not?
> 


How can we verify if two E01 images are the same? 
> 


## Task #5 – Reflect on what you learned in this lab





