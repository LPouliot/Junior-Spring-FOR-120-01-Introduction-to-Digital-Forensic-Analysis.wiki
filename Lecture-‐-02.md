# Forensic Image Formats 

## Overview

The most commonly used image formats are:
* Raw Images (dd)
* EnCase EWF (E01)
* FTK SMART
* The Advanced Forensic Format (AFF)

## Raw Images (dd)

This is a bit-by-bit copy from an evidence source

Will create the same size, even if the drive itself contained very little data

contain no additional metadata information about the image file itself (name, size, timestamps, and other information in the images's own inode).

## What is missing:

Desired forensic features, such as:
* Cryptographic hashing
* Improved error handling
* Logging
* Performance enhancements (Compression)
* Verification checking
* Progress Monitoring (forensic imaging cant take many hours)


## EnCase EWF **(Eo1)**

IMPORTANT!

The Expert Witness Format (EWF) is a proprietary format from EnCase

Supports many features, such as metadata, compression, encryption, hashing, and split files

Forensic file formats are sometimes called evidence containers 

![image](https://github.com/user-attachments/assets/1a7afbac-dd58-4ea7-b64e-5e517b942523)

(dd is the orange box)

Metadata contains timestamps, and they never match 


## Verification 

E01 vs dd:
* does not come integrated into dd, should exactly match the source 
* E01 does not match, the metadata will not match, evidence must be isolated to compare hashes 


## FTK SMART

Also, a proprietary format from AccessData

Supports many features, such as metadata, compression, encryption, hashing, and split files


## The Advanced Forensic Format (AFF)

Includes all the expected features of a forensic format and also includes additional encryption

Its open-source implementation and extendable file format (new features can be added) to store disk images and associated metadata. 


 