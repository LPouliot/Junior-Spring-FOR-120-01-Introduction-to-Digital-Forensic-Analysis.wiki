# Simple Analysis Case 
# (Investigating a Suspect Drive)


## Notes:
1. You are required to provide screenshots of any step performed during the Lab. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
1. A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed. 
1. Submission rules: please submit all answers to canvas.
1. Make sure to always report the image verification results.

## Task #1 – Finding the hidden file

You work in a digital forensic firm and you received a hard disk drive for a suspect. 

We know that the suspect has hidden a file in the disk since the suspect was talking to a friend and said “I will save the file in my new disk and send it to you”. Your manager asked you to find that file.

To finish the investigation, you need to perform the following:

IT’S IN DOWNLOADS BECAUSE I AM USING VMWARE HORIZON TO GENERATE THIS

Attach the [VHD file](https://drive.google.com/file/d/1uXYGrgzNyHdQ3rBd5VlBXjUn9_nbLS21/view) as read-only, since this is the evidence drive

![image](https://github.com/user-attachments/assets/e4f2913a-c723-4cc2-bfe0-2dfde455c347)

![image](https://github.com/user-attachments/assets/cf3be52d-a9a5-4648-9fea-9dfcbdbc9f9a)

Create a dd image copy of the disk, with fragments of 50 MB
* Acquire a physical image of the drive
* First step was to take a physical image of the VHD. This will be the image I work with later when searching for the hidden file. Select the “Physical Drive” option. 

![image](https://github.com/user-attachments/assets/a6b42c96-410e-42a9-8402-38ada73b2598)

Since Disk Management showed that the VHD is attached as Drive 2, I selected PhysicalDrive2 as the source drive to image. This will image the entire drive, including unallocated space.

![image](https://github.com/user-attachments/assets/e3619ff8-1244-4bd2-8160-c300b7991fc7)

![image](https://github.com/user-attachments/assets/f6d4f6f0-b29b-48ea-b0e4-7a36af7662e7)

This is saved in the downloads folder as I am using VMware and do not have access to my D: Drive 

![image](https://github.com/user-attachments/assets/b5a71e8a-a2e3-4931-a371-0dfeeab27341)

Acquire a logical image of the drive partition (or partitions) 
* Next, I had to take logical images of the VHD evidence partitions. This means that I had to take a logical image for the first partition, Drive 1 (E:), and then Drive 2 (F:). In this image, I started with Drive 1 (E:).

![image](https://github.com/user-attachments/assets/64420b36-f36c-459e-a9a9-8ad16dfd2482)

![image](https://github.com/user-attachments/assets/2f436613-b0ed-4a16-9b49-cfef04572383)

This is saved in the downloads folder as I am using VMware and do not have access to my D: Drive 

![image](https://github.com/user-attachments/assets/de5fbf1b-e48d-404d-80a8-66fe744e50de)

Now for Drive 2 (F:)

![image](https://github.com/user-attachments/assets/1710306b-859a-4682-9237-46963213bd34)

![image](https://github.com/user-attachments/assets/9b6aa7cc-29e3-48ed-98e9-c90ac1516dde)

![image](https://github.com/user-attachments/assets/b9632d27-1fc1-4772-b760-e66dc230b3b1)

Search for the file and provide a screenshot of the hidden file. Hint: file is not visible in the file system
* I decided to use FTK Imager to find the hidden file in the drive. I used the physical image of the VHD evidence since the lab instructions informed us that the image was not hidden in the file system. Since logical images only cover the file system

In FTK Imager: Add evidence item > image file > select the first fragmented file, as shown below: 

![image](https://github.com/user-attachments/assets/3b326be3-7973-4a6e-be78-673ca55073f8)

![image](https://github.com/user-attachments/assets/72d08fef-4324-4e90-9a52-1d2964a788b3)

![image](https://github.com/user-attachments/assets/8bf02ddb-9f11-45b0-b79e-00e74eb6a5b1)

Identify the start of the file (see [Gary Kessler’s File Signatures Table](https://www.garykessler.net/library/file_sigs.html))
* Since FTK Imager is a forensic tool, it will know that it needs to pull the other fragmented image files of the physical image to show all data. 
* Using “Ctrl+F,” I searched for the hex signature of a png file “89 50 4E 47 0D 0A 1A 0A,” as documented on the Gary Kessler File Signatures page. 

![image](https://github.com/user-attachments/assets/33749be7-d5f3-462d-905a-4c17702907b7)

![image](https://github.com/user-attachments/assets/a3c68bc5-0d83-4336-a899-38d724771c1a)

Identify the end of the file

![image](https://github.com/user-attachments/assets/981106ed-c2cd-4797-85c7-6968d3c57495)

According to [Gary Kessler’s File Signatures Table](https://www.garykessler.net/library/file_sigs.html), the ending is “49 45 4E 44 AE 42 60 82 (IEND®B`‚...)

![image](https://github.com/user-attachments/assets/4e5874a2-a4ec-4353-a7d2-043ad7c095f0)

Select all of the data
* FTK Imager: right-click data and select “Save selection…”

![image](https://github.com/user-attachments/assets/ec1350ca-d426-4134-bd7c-9bde1470eec6)

![image](https://github.com/user-attachments/assets/ab54b124-bbe7-4493-8ef8-a017ac0f69bd)

![image](https://github.com/user-attachments/assets/8e7c18cd-eeb8-4f42-8d6c-411d3502f75c)

010 Editor: copy hex data from FTK Imager, open new hex file in 010 Editor, paste hex data and save the file

## Task #2 – What is the image hash 

Restore the file and calculate its MD5 and SHA1 hashes.

![image](https://github.com/user-attachments/assets/4c5a1d36-9490-4b78-94c9-3fcc2eaf3d00)

I opened up the file using the saved Lab5.1.png, which then gave me this image. 

HashMyFiles was downloaded onto the VMware Horizon VM to locate the SHA1 and MD5 hashes of the hidden PDF file.

![image](https://github.com/user-attachments/assets/6c7d2e97-ec4c-4e0b-aad5-bd3b6d7e8399)

## Task #3 – Reflect on what you learned in this lab

In this lab, I learned how to differentiate between Logical and Physical Images, as only one of them was holding the corresponding information I needed to find the hidden file. I then learned how to use [Gary Kessler’s File Signatures Table](https://www.garykessler.net/library/file_sigs.html), using it to locate the correct header and trailer of the file type within the Physical Image. I learned how to copy the header of the file down to the footer and save it as the correct file type, accessing the hidden information. Lastly, I learned how to use HashMyFiles to locate the hidden file’s MD5 and SHA1. I did not use 010 Hex Editor as it was not available on the VMware VM, but it is possible to open the fragmented physical image there.
















