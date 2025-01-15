# Interesting Readings

[Practical Imaging - Ch1 - Storage Media](https://www-oreilly-com.cobalt.champlain.edu/library/view/practical-forensic-imaging/9781492018049/xhtml/ch01.xhtml)

# Reading

1. [Transition to Advanced Format 4K Sector Hard Drives](https://www.seagate.com/tech-insights/advanced-format-4k-sector-hard-drives-master-ti/)

2. [Flash memory](https://www.wikiwand.com/en/Flash_memory)

3. [Seagate HAMRs out a roadmap for future hard drive recording tech](https://www.theregister.com/2018/11/02/seagate_hamr_roadmap/)

4. [HAMR: the Next Leap Forward is Now](https://blog.seagate.com/craftsman-ship/hamr-next-leap-forward-now/)

5. [Device-Managed Shingled Magnetic Recording (DMSMR)](https://blog.westerndigital.com/dmsmr-device-managed-shingled-magnetic-recording/)

6. [Shingled hard drives have non-shingled zones for caching writes](https://blocksandfiles.com/2020/04/15/shingled-drives-have-non-shingled-zones-for-caching-writes/)

7. [Microsoft Nearly Doubles IOPS using Seagate Exos with MACH.2 Dual-Actuator Technology](https://blog.seagate.com/enterprises/microsoft-nearly-doubles-iops-seagate-exos-mach2-dual-actuator/)

## Storage Media

Three categories:

* Magnetic media
* * Hard Disks and Tapes 
* Non-volatile Memory (flash)
* Optical media

## HHD - Various Form Factors 

Talking about Hard Drives, SSD, Storage Chips

Sizes:
* 3.5
* * Backup Drives
* * For Servers
* * Not as common

* 2.5
* * Standard Drive

* 1.8
* * Not that common
* * Smol

![image](https://github.com/user-attachments/assets/38935251-bd4a-4599-8956-d18b72c9bfda)


SATA Drive
* Card-edge type
* Most common
* cables connect in card

PATA drive
* Pin connector
* Connect cables to pins

![image](https://github.com/user-attachments/assets/f9ecd52e-fe35-48e5-a718-15deb125ec6c)

SCSI - small computer system interface:
* Scuzzy
* Still around
* various SCSI PIN connectors
* * 25 to 68 pins

![image](https://github.com/user-attachments/assets/dab75b76-f68b-430a-8c0f-0de6b58d9e86)


SCSI Interface:
* Uses Molex power 
* * four round chunky pins

SCSI-2: 50-pin interface molex power

SCSI-3: 68-pin interface molex power

SCSI-3 Variant: 80-pin interface molex power

![image](https://github.com/user-attachments/assets/5f5892d8-6c29-4f34-b896-a89294e09bf8)


PATA/IDE Interface:

* 40-position connector, 39-pin interface

* IDE drive jumper options
* * Master
* * Slave  (???)
* * Cable select
* * _Note original jumper setting prior to imaging_

* Standard power connector

IDE - Integrated Drive Electronics:
* * Aka PATA
* * A little older so not as common

![image](https://github.com/user-attachments/assets/57e280f7-e6a1-4497-8d0c-690f7a124e5b)

IDE Hard Drives:

![image](https://github.com/user-attachments/assets/e13eb238-270e-4880-a1e6-9d1802f30b31)

SATA Interface:
* More common to have SATA interfaces
* Integrate Images

![image](https://github.com/user-attachments/assets/019d881a-f138-400e-a980-b8c4adad562a)

Current Technology:
* SATA - Serial Advanced Technology Attachment
* SAS - Serial attached SCSI
* They look the same!

![image](https://github.com/user-attachments/assets/4f1901e6-e294-474c-aa5e-d09e0b3d26df)


Speeds:
* Include Image
* Choose SAS or SATA drive

![image](https://github.com/user-attachments/assets/9d54feff-67ad-4f5d-abb3-17d9145b0ccd)


Disk Drive Basics:
* Actuator has an arm that reaches out and has a point called the head
* Platters is where data gets stored
* Spindle, spinny spin 

![image](https://github.com/user-attachments/assets/a5220b28-cc93-4dab-bdf0-a59f7827a8e3)

Where does data reside:
* Disk Platter - round, flat, magnetic, or ceramic discs in a hard drive that hold the actual data
* Made of two materials:
* * Substrate metal
* * magnetic media coating 
* Two sides:
* * Start with top to bottom
* * Platter 1 - Side 0 (top) and Slide 1 (bottom)
* * Platter 2 - Slide 2 (top) and Slide 3 (bottom)

![image](https://github.com/user-attachments/assets/6e820364-0769-42be-98de-53779c1b8f95)


Track:
* Concentric circles where all  the information is stored
* Modern disks contain 10k+ tracks
* Each platter within a hard drive will have the same amount of tracks
* The width track is 0.115 mm or less
* Can be boosted by increasing the number of data bits packed on each track
* The measurement of data density is called areal density 
* * Lower areal density has fewer track bits
* Calculated by multiplying the number of tracks per inch by the data bits per inch
* The dots are Track Bits, more can be added

![image](https://github.com/user-attachments/assets/1e0a4fe5-37b7-4bd1-ab58-1244f483ffbb)


Tracks and Sectors:
* Track numbering starts from 0 and starts from the outside of the platter

![image](https://github.com/user-attachments/assets/b62a7930-1839-40a4-8596-3be8b4b7cbf4)


Cylinder:
* A group of tracks in a hard drive that can be accessed at the same time by the read/write
* Typically we refer to the cylinder and not the track number
* **Num of Cylinders = Num of Tracks**

![image](https://github.com/user-attachments/assets/92465c23-ed36-482b-907a-84b7ae445fad)


Disk Drive Terminology:
* Number of cylinders (tracks), heads (sides), and sectors (aka CHS) uniquely identify the physical geometry of the storage units on a disk
* CHS also yields disk capacity:
* Capacity = Cylinders x Heads x Sectors x sector_size (512 bites per sector)

Calculating Disk Capacity:

![image](https://github.com/user-attachments/assets/3507ca37-8c7f-4112-984f-93734ccccf43)


Where does the data reside:
* Why more than 1 platter?
* * More storage!
* * As more platters are added to the fixed HDD space, the gaps between each disk decreases
* * But this can become damaged by vibrations and platter surface imperfections
* The TREND has been to decrease the number of platters by increasing the area density on each

Sectors:
* The physical unit of hard drive data storage
* A bucket to store parts of a file into
* Typically 512 bytes in size + some additional bytes for internal drive control
* 1 sector = 4096 bytes (4K) for new disks 
* ID Information
* * Sector # and status (good/bad)
* Synchronization fields
* * helps drive controller guide the read process
* ECC
* * Error-correcting code that ensures data integrity
* * Hard drives aren't perfect, they made sure that 90% of the drive is useable

![image](https://github.com/user-attachments/assets/e4f37c52-be2a-40e3-a29b-a8032fbe4c6d)

Example:

![image](https://github.com/user-attachments/assets/b8fb9633-d53e-49ef-928b-8478ddf8f2cd)

![image](https://github.com/user-attachments/assets/14eba7b3-9686-4df8-9464-b476308881c6)

![image](https://github.com/user-attachments/assets/74767a6b-25fa-4a6d-a5a2-049b23dd25cc)


Sectors pt.2:
* Bad sectors
* * Areas of the platter that are damaged and not useable
* * Caused by: Excessive read/writes, Certain viruses, Sudden voltage surges
* The process of identifying Bad Sectors - Defect Mapping 
* Modern hard drives will have a pool of reserved to pull from when one fails 
* * Called Spare Sectoring 
* When bad sections are found, they cannot easily be seen by any operating system
* Hardware devices suck as the PC -30000 is required
* Include Image!
REVIEW:
* Physical storage container for data
* lives on tracks
* typically 512 Bytes or 4kB 
* Metadata (info) stored in each sector that helps hard drive functionality
* Sectors can fail



