# Forensic Image Mounting

## Overview:

The lab consists of four tasks. The aim of the lab is to practice image mounting and understand the different mounting options that both FTK Imager and AIM tools provide.

## Notes:

1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas. 
1. Make sure to always report the image verification results.


## Task #1 – Image Mounting using FTK Imager / _Read-Only Mode_


Mount the physical E01 image you created in Lab 2.2 in read-only mode.

> File
>
> Image Mounting
>
> ...

![image](https://github.com/user-attachments/assets/19433754-6421-4ee6-bcd2-7699f525c39d)

> Mount

![image](https://github.com/user-attachments/assets/ee9ddf33-8bd0-4021-988a-c70f9f54916e)


Check the image contents using File Explorer. Under which letter was the image mounted?
* Letter E is the letter where the image is mounted, meaning the E Drive. This is the next available drive for the image to be mounted to.  

![image](https://github.com/user-attachments/assets/a8f42683-0403-4b8d-9eae-c4a0d1affe47)

Can you create a new folder inside the mounted image? Why?
* It is read-only, you cannot make a new file, the option to is greyed out. This is because of the Mount Method type chosen, which was Block Device / Read Only, so no chances to the image will be made and nothing can be added.

What are the other available mount _types_ in FTK Imager, and what is the difference between them?
* Explain!

![image](https://github.com/user-attachments/assets/2d9e21f1-87ce-4932-8d7b-d787ec26f778)

What are the available mount _methods_ in FTK Imager, and what is the difference between them?
* Explain!

![image](https://github.com/user-attachments/assets/b8c7c8ef-9b20-4a5a-add3-d63e3ebda15a)

Unmount the image

![image](https://github.com/user-attachments/assets/34a2f96e-b131-44df-b4f3-4ed069e15c97)

![image](https://github.com/user-attachments/assets/c107887a-74aa-4165-b4a5-cc9318e0d5a2)

## Task #2 – Image Mounting using FTK Imager / Writable Mode

Mount the physical E01 image again using FTK Imager but this time in writable mode.

![image](https://github.com/user-attachments/assets/0f791931-d19e-4902-97a6-57440ecbf81e)

Where was the cache file stored, and why is it used?
* It has an option to write a cache folder in the same area where the file is. It’s under .adcf name

![image](https://github.com/user-attachments/assets/2218b9e7-4635-406f-9f16-91e0175d46c0)

Can you create a new folder? Why?
* Yes! Because we choose it to be writable 

![image](https://github.com/user-attachments/assets/92bafea3-7231-4e90-8bcb-f9826df4bbf1)

Unmount the image

![image](https://github.com/user-attachments/assets/b8b79c01-22ff-438f-a8f5-6df7b1aa5e8d)

## Task #3 – Image Mounting using Arsenal Image Mounter

Download the [Arsenal Image Mounter (AIM)](https://arsenalrecon.com/downloads/) tool if it is not installed (check C:\Program Files first).
* Bookmarked!

![image](https://github.com/user-attachments/assets/1c0c828a-0a74-44e8-a0c0-cc11ef05106d)

Mount the physical E01 image that you created in lab2.2 by selecting the option “Mount disk image file” from the File menu or simply click on the Mount Image button.

![image](https://github.com/user-attachments/assets/efd53172-842c-401f-a211-7b5e09494170)

What are the available mount options, and what is the difference between them?

![image](https://github.com/user-attachments/assets/e9e07dc3-0d54-4ddd-8f42-ec249bb5d369)

![image](https://github.com/user-attachments/assets/7a698208-b65f-4df0-a153-58b898dcaf07)


Unmount the image.

![image](https://github.com/user-attachments/assets/897ad449-f40e-4197-9eae-d52e28609ff8)

## Task #4 – Reflect on what you learned in this lab



















