# Disk Write Blocker

## Overview:

The lab consists of three tasks. The purpose of the lab is to teach you how to use the write blocker to acquire an image of a disk drive.

## Notes:
1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas. 
1. Make sure to always report the image verification results.

## Overview

You have been tasked to perform a forensic acquisition from a single volume contained on an SSD disk provided to you by your client. Your boss and forensic lead in the lab have given you the following specific instructions, which are in the following tasks.

Note that you should provide a write-up of the work performed. Do not forget to include software/hardware configurations, make, model, and version numbers. Provide images/screenshots for the process.

*** 

## Task #1 – Creating an E01 image of the first partition - First Analyst

Image the 1st partition on the provided SSD disk in Windows using FTK Imager. 

> When plugged in, in Disk Management there should be a new disk called Disk Three, should say read only!

![image](https://github.com/user-attachments/assets/7179542a-6a36-49c9-bc52-c6bda182dbe6)

Make sure to use the WriteBlocker to avoid writing over the disk.

> (Both switches are turned to the left, there should be an orange light when turned on and orange and blue light when turned on and connected to the SSD)
>
> File > Create Disk Image 
>
> LOGICAL DRIVE

![image](https://github.com/user-attachments/assets/98222aec-169e-4ae3-8f6f-a2cfb2d2ea54)

Create an E01 file as output. 

> Add 

![image](https://github.com/user-attachments/assets/033214e7-87d3-47d5-9a65-464b3d9dbd04)

![image](https://github.com/user-attachments/assets/9d930f25-1046-4d47-bf47-1cdebf525f30)

![image](https://github.com/user-attachments/assets/6adedb7c-6662-4cff-8a02-393b9f68cde1)

Provide SHA1 & MD5 hashes.

![image](https://github.com/user-attachments/assets/5a738700-4ab8-4d80-a6b1-5784f688b895)

![image](https://github.com/user-attachments/assets/0d66918a-d57f-4dcb-a599-3b7889b7b359)

***

## Task #2 –  Creating an E01 image of the first partition - Second Analyst

Now repeat the same steps and create an E01 file as output. 

Provide SHA1 & MD5 hashes.

![image](https://github.com/user-attachments/assets/b3817746-9c67-4b9c-9897-bcea9ba22a33)

![image](https://github.com/user-attachments/assets/b000911b-e453-4c3e-8059-b87a907e7740)

![image](https://github.com/user-attachments/assets/1a4453a9-3457-4b77-b01d-3641251af3f2)

![image](https://github.com/user-attachments/assets/5ed710be-f1d3-4482-9055-d036169dd370)

![image](https://github.com/user-attachments/assets/7c7f36c1-d6ad-40b9-a8ae-884539a7f840)

![image](https://github.com/user-attachments/assets/43d08850-9cf2-48fe-99b7-b4debebd89f6)

![image](https://github.com/user-attachments/assets/56d157ec-e912-40ec-be58-302c807093d9)


## Task #3 –  Cross Validation

Add both images to FTK Imager and check if they are the same

![image](https://github.com/user-attachments/assets/cdf38702-54ad-4179-bb01-51b20031b593)

![image](https://github.com/user-attachments/assets/38f4ffe7-1f8e-4a24-9c93-9b3dd49b93fc)

## Task #4 – Reflect on what you learned in this lab







