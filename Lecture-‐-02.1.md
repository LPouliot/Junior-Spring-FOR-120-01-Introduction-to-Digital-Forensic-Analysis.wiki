# Evidence Acquisition

## What should you do when acquiring evidence?
* Chain of Custody 
* Ensuring integrity 
* * When making copies, keep the original the same 
* Do not change anything about the raw evidence 
* Visual proof of everything 
* * screenshots and photos of everything
* Dense documentation 

## Digital Forensics 

The ultimate goal of a digital forensics investigation is to preserve, identify, acquire, and document digital evidence to be used in a court of law.
* May hear things like malware analysis (kinda the same)

![image](https://github.com/user-attachments/assets/77d9dac2-faec-4f84-ae68-357e01e418bb)


## Digital Forensics Acquisition 

The most important step in digital forensics 

A **single shot chance** 

Not mistakes allowed

Looking through files or booting up the computer will destroy the evidence 


No matter the type of data, you should always keep in mind that the digital evidence is fragile and volatile

Hence, methodological procedures should be followed to ensure the integrity of the data during the assessment process

Things to consider:
* Order of volatile 
* Imagine methods
* forensic image file formats 
* capabilities of imaging tools
* keep continuity in mind 
* write-blockers
* image validation
* last but most important documentation, aka CoC. 


## Order of Volatility

The first two rows of evidence types can only be captured in case the investigated machine was running 

![image](https://github.com/user-attachments/assets/cadb02c2-c6ed-4201-9673-3901832972d2)


## Digtial Forensic Image

During a forensic investigation, we cannot preform tasks directly on the original evidence, since it will be considered contaminated!

If I cannot work on the original evidence, I should create an image (sort of copy) of the evidence 


## Copy vs Image

A copy provides the actual data of a file without any extra information, such as the file's metadata. 

Due to the importance of metadata and other information on the drive, digital forensic investigators capture an image of the drive

Imaging an evidence drive allows capturing the entire drive **bit-by-bit**, including actual files, data in slack space, swap files, and unallocated space (which may contain deleted files)

![image](https://github.com/user-attachments/assets/e21aa001-d783-45ee-a512-113da4d833d6)

Imaging - do not copy evidence!!

## Clone vs Image 

If a drive fails, you can replace it with its clone, not its image

since the forensic image is stored as a file!

However, you can compress and fragment an image

## Acquisition Tips

Create two images from the evidence drive, hence, in case one got corrupted, the second one can be used for further analysis

Use two different tools for image acquisition 


## Chain of Custody

![image](https://github.com/user-attachments/assets/ea96d096-7da4-448d-aecd-8d0ce6e4b53a)

Photos can be attached to the CoC to show the state of the evidence at the time of collection. This is very important in case of acquiring a powered-on machine, which has running applications on its screen.

You can also include a photo of the disk label for example.

![image](https://github.com/user-attachments/assets/97e1e462-6d9b-418e-b7e2-f01f956f864e)


## Validating Data Acquisition

The acquisition validation is used to ensure that the forensic image is identical to the source

The validation of digital evidence involves using **a hashing algorithm** to generate a hash value (aka fingerprint), a unique binary or hexadecimal number. 


Identical files will always have the same fingerprint even if their names have been changed

Integrity check guarantees that the data has not been corrupted or altered during the acquisition process. 

![image](https://github.com/user-attachments/assets/496453fe-f0cb-494b-95f2-42981d466ce7)

![image](https://github.com/user-attachments/assets/ff54ec38-8e7a-4cea-b179-ae69d5e499ba)

The data integrity should be verified using verification algorithms, such as:
* Message Digest 5 (MD5) hash
* Secure Hash Algorithm 1 (SHA-1)
* SHA-2

No matter the length of the input, all outputs will have the same length 


# Acquisition Methods

## Physical vs Logical Acquisition 

## Physical Image 

The physical image is the entire hard drive; it copies all zeros and ones on the drive 

Hence, a physical image of a 1TB drive will generate an image file of size 1TB

This is the most common in digital forensics and it is important in case you suspect that the evidence has been deleted or modified. 

![image](https://github.com/user-attachments/assets/693e7919-7061-4679-ba60-53bac88300bc)

## Logical Acquisition 

The logical image is part of the hard drive, a certain volume(s) of the drive

EX, if a hard drive contains two partitions, D and E, the logical image would be data from E: drive or D: drive'

![image](https://github.com/user-attachments/assets/f9022549-1ecb-421c-b4c7-268d24baa782)

This is very useful in case you are interested only in the information contained in a drive

In some cases, you know what files you need for the investigation 


## Live vs Static Acquisition 

## Live Acquisition 

If the target machine is powered on and running, the acquisition is called live acquisition (aka Online Acquisition). The live acquisition helps to collect important information, such as **memory contents, unencrypted data, passwords, and open network connections.** 

 In live acquisition, it will be **difficult to avoid contamination**, since the tools and commands you will use will change the time and date of file access, use DLLs or shared libraries, trigger malware, or even reboot the device. 

In some cases, the investigated device cannot be brought down.

Do not change the power state, stays on- stays on. Stays off- stays off. Mobile devices and laptops are mainly affected by this

## Static Acquisition

The static acquisition (aka dead acquisition) is when the target machine is powered off. 


In such cases, you could remove the hard drive and connect it to a **hardware write-blocker OR boot it into a live forensic OS**. 

The write-blocker will prevent the modification of the hard drive since the device allows read-only from the evidence drive. 


Examples of static data are **emails, images, word documents, web activity, spreadsheets, slack space, swap files, unallocated drive space, and deleted files.**

## Local vs Remote Acquisition 

Local Acquisition:
* You have physical access to the investigated system

Remote Acquisition:
* You will need network tools to create connections for evidence acquisition.

