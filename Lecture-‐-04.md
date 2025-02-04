# Image Mounting


## Image Mounting

Disk images cannot be opened like traditional files, hence you can access it either using a forensic tool to analyze its contents or mount the image to view its contents in a file-system view.

![image](https://github.com/user-attachments/assets/3d24632d-fe70-4713-9ced-53a8c758690c)

Mounting enables you to view the image of a virtual disk drive. 

![image](https://github.com/user-attachments/assets/5c6fe94a-a1de-48f8-ac0f-4948eeaef628)

Windows:
* C: , D: , E:

Linux:
* /dev , /sdx#

Mounting is a process in which the operating system makes files and directories on a stage device available to access via the computer's file system.

unmounting is the opposite process of mounting where the operating system cuts off all access to the files and directories on the mount point. 

Mounting usually views the forensics image in read-only mode to guarantee its integrity 

However, many tools allow mounting with writing mode and allow you to make modifications to the image file.

These modifications may be saved to the original image or to a cache file to retain the image integrity.

## Why do we need mounting?

Some cases, it is preferable to mount a forensic image file to view and interact with its data using the file system. This will make it easier to:
* Run a third-party application, such as antiviruses.
* View files via their native applications. E.g. browse the files using Windows Explorer the same way the user did.
* Easily copy files from the mounted image to your machine.
* No need to analyze the unallocated space
* Run parsing scripts and searches from Windows or Linux.

## Self Reading

The data is stored in your computer in specific, structured file formats. This format is defined by the used file system.

To interpret the data properly, the computer should be able to recognize and read this format If the computer does not recognize the format, it will return errors. 

Also, forcing your computer to work with corrupted or unrecognized formats will cause it to write data incorrectly, possibly rendering unrecoverable all the files stored on the media.

Mounting ensures that your computer recognizes the media's format; if your computer cannot recognize that format, the device cannot be mounted. 

When media is successfully mounted, your computer incorporates the media's file system into your local file system, and creates a mount point, a locally available link through which you access an external device.







