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


File Fragment on HHD:
* The spindle does not stop, same with the platter 
* Platter spins clockwise
* The file system doesn't care about sector order
* Modify data may not hit the sector exactly by selecting a different sector
* File fragmentation - when data is separated via different sectors that can be anywhere (different sectors, sides, etc)
* Hard drives make it easy to get data back, it doesn't really delete data they can override it, It is easy to get data back even after it is deleted months ago

![image](https://github.com/user-attachments/assets/be3f6513-936e-49f1-83bf-283834091a7d)


## SSDs

Short-Term storage that needs to be fast 

Solid State Drives:
* Different from hard drives
* They are storage chips mounted to a circuit board
* SATA and SASS is being used

Advantages over HD:
* Constant seek time (even for random access)
* File Fragmentation is not an issue
* No moving parts, shake all you want
* * No mechanical failure problems
* * Fast startup time (no spin-up)
* * no motor noise
* Lighter in weight
* Low power

Problem Areas:
* The overwriting process is complicated & expensive
* * read-erase-modify-write cycle
* cells have limited life/cycles
* * wear and leveling must be used
* data recovery issues
* data carving issues
* power faults can
* cause data loss or 
* worse, a bricked device

SSD Internals:
* Flash-based storage
* * NAND flash
* Controller
* Green outline - cells 
* Blue outline - controller

![image](https://github.com/user-attachments/assets/8e0313b5-f7f7-42f5-8907-a41a1aba2a46)

![image](https://github.com/user-attachments/assets/1898ffc7-cc03-4dc3-a8a9-4cce294ba4a2)



SSD Internals - Data Storage:
* Data is written in blocks & pages
** Typical block will be 1MB or larger
* Mapping to LBA (sectors) is maintained
* Every block is split up into multiple pages
* Every page is in 512 bytes in sections

![image](https://github.com/user-attachments/assets/5981c917-638f-4acb-ac62-b74f19b42cd4)


Erasing & Write Amplification:
* Write is fast
* * But rewrite/overtime involves an additional erasing step
* * Entire blocks (not pages or sections) must be erased
* The process is called Amplification
** The default process

![image](https://github.com/user-attachments/assets/8c1acf88-765d-4b1e-a047-a108f0a01fcd)


Optimization Strats:
* Keep data in sequence as long as there are spare pages in the file
* Page D is marked as 'stale' or ignored
* Page F is now holding the new data

![image](https://github.com/user-attachments/assets/ea30a3df-5675-4163-b3ce-7a6d2d9a84dd)


Garbage Collection:
* F-P is moved to block 300
* The entire 544 block is marked stale and is now opened for new information after being erased

![image](https://github.com/user-attachments/assets/2d6f8d33-6972-4b60-8189-ef8f810ecea8)


The TRIM Command:
* File deletion on the normal HDD
* * File is marked as deleted in the file system's database
* * HDD has no clue which sectors are freed up
* * TRIM marks data blocks as stale

* SDDs need to know this info
* * Modern OS has support for this command
> Windows 7+
>
> Mac OSX 10.6.8 +
>
> Android 4.3 +
>
> Linux kernel 2.6.28 +


Overprovisioning:
* Individual memory cells have limited read/write cycles
* * Few thousand cycles (5,000 - 50,000)
* Like hard disks
* * SSDs have extra capacity not accessible by normal users 
* Unlike hard disks
* * Approx 10-25% more storage than the stated capacity
* * Overporvisioned areas are continuously used

* Ware-leveling
* * when trying to balance waring 
* * If a cell fails, loses around 15% of all space

* The controller keeps track of failed sectors/cells

Forensics On HDD, SSD:

* Imaging (forensic data copy) issues?

* Access to Deleted files?

* Built-in encryption? 


Unpartitioned vs Unallocated partition:
* Unpartitioned space - The space that is not formatted to hold data, it m a y hold active data but it is not accessible 
* Unallocated space- Not holding active or any data, it is unallocated

![image](https://github.com/user-attachments/assets/206bce3d-7c24-4b5c-9d0f-4f66eb8e85e1)


![image](https://github.com/user-attachments/assets/234d2675-332e-4452-878b-9af7c7c44add)


Slack Space:
* Slack space is anything that is left over in a block that is not being used 
* * Ex: File 1 is allocated to Blocks 1,2, and 3

![image](https://github.com/user-attachments/assets/c9450d5b-f34e-4446-aade-f35ccbd15674)














