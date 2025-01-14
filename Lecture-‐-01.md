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

# Include Images 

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

SATA Drive
* Card-edge type
* Most common
* cables connect in card

PATA drive
* Pin connector
* Connect cables to pins

SCSI - small computer system interface:
* Scuzzy
* Still around
* various SCSI PIN connectors
* * 25 to 68 pins

SCSI Interface:
* Uses Molex power 
* * four round chunky pins

SCSI-2: 50-pin interface molex power

SCSI-3: 68-pin interface molex power

SCSI-3 Variant: 80-pin interface molex power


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

SATA Interface:
* More common to have SATA interfaces
* Integrate Images

Current Technology:
* SATA - Serial Advanced Technology Attachment
* SAS - Serial attached SCSI
* They look the same!

Speeds:
* Include Image
* Choose SAS or SATA drive

Disk Drive Basics:
* Actuator has an arm that reaches out and has a point called the head
* Platters is where data gets stored
* Spindle, spinny spin 
* Include Image

Where does data reside:
* Disk Platter - round, flat, magnetic, or ceramic discs in a hard drive that hold the actual data
* Made of two materials:
* * Substrate metal
* * magnetic media coating 
* Two sides:
* * Start with top to bottom
* * Platter 1 - Side 0 (top) and Slide 1 (bottom)
* * Platter 2 - Slide 2 (top) and Slide 3 (bottom)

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


Tracks and Sectors:
* Track numbering starts from 0 and starts from the outside of the platter
* **Integrate Image**

Cylinder:
* A group of tracks in a hard drive that can be accessed at the same time by the read/write
* Typically we refer to the cylinder and not the track number
* Num of Cylinders = Num of Tracks
* Include Image

Disk Drive Terminology:
* Number of cylinders (tracks), heads (sides), and sectors (aka CHS) uniquely identify the physical geometry of the storage units on a disk
* CHS also yields disk capacity:
* Capacity = Cylinders x Heads x Sectors x sector_size (512 bites per sector)

Calculating Disk Capacity:
* Include Image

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
* Include Image

Example:
* Include images!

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



