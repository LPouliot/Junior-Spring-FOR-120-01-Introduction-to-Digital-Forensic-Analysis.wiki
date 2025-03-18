# Case Creation using Forensic Tools


## Notes:

* You are required to provide screenshots of any step you have performed. Screenshots should clearly show any step used and its results. This could be done using a tool such as the “Snip and Sketch” tool, to highlight your work.
* A thorough explanation and analysis are required to demonstrate your understanding of all steps that you performed.
* Submission rules: please submit all answers to canvas. 

***

Required Tools:

> Magnet AXIOM, Oxygen Forensic Detective, Autopsy

For this assignment, we will be creating cases for the Simple Investigation labs that come after this assignment. Please download the evidence [here](https://drive.google.com/file/d/1L1bTLzwnWyG0s6QrjNU9rcX449GhX-K4/view?usp=drive_link).

A portable case is a partial copy of a complete case database/file from a forensic tool. To create a portable case, you must first be able to create a normal case in the forensic tool.

***

## Task #1 – Create a Case in Magnet AXIOM

Open Magnet AXIOM Process and verify the license if need be.

![image](https://github.com/user-attachments/assets/3da1fecd-62f6-4a8a-a12f-99605dc2e302)

![image](https://github.com/user-attachments/assets/088a4992-c1a8-41b1-8c16-8ea255abd7fb)

![image](https://github.com/user-attachments/assets/239e28dd-8376-4b3b-aabf-24a88550047c)

Select “Create New Case”.

Enter the case details as below and provide a screenshot:
* Case number: Simple Investigation
* File paths for case files and acquired evidence: personal folder location on D drive if applicable

![image](https://github.com/user-attachments/assets/f0e9406b-56ca-4b9b-abb3-b60aaa91e1d8)

Select the forensic image as the evidence source (Computer > Windows > Load Evidence > Image). Provide a screenshot of the table of sources.

![image](https://github.com/user-attachments/assets/ef844195-9517-4185-82c4-232da6179af4)

![image](https://github.com/user-attachments/assets/4920f84c-f174-4d13-8b40-813945faa771)


Note: at this point, you may want to switch to another tool, as this will take some time. Return when the case has been fully processed.

![image](https://github.com/user-attachments/assets/2b46410d-e124-4900-8256-8fdde8964d58)


Provide a screenshot of the scan settings and of the fully processed case

![image](https://github.com/user-attachments/assets/23df0992-2321-4bf4-bb2f-964f2019a261)

To create a portable case, go to File > Create Portable Case.

![image](https://github.com/user-attachments/assets/46b42eb0-7928-4948-8688-5bfcfe5ad2b6)

![image](https://github.com/user-attachments/assets/a2bda54b-1898-45d8-a58a-5540f9e229d6)

What is the difference between using the default template and selecting all evidence in terms of what artifacts are selected?
* Seems to be a size difference, where the default can take less time because it takes specific artifact types, columns, and format options instead of everything. 

![image](https://github.com/user-attachments/assets/73161b7c-92a0-4b92-8d33-403c7944d7de)

Select the default template, and with the rest of the settings set to default, save the portable case on the D drive.

![image](https://github.com/user-attachments/assets/8e14be92-54db-4baf-bf22-b5cafeebca99)

Opening the portable case (double-click the MFDB file) and provide a screenshot of the case.

There is a case file under this file that is the original full case

![image](https://github.com/user-attachments/assets/d5969700-e35c-499b-a1be-2d3010f2c005)

To find the Portable Case:

> AXIOM > Portable Case > Case Files

![image](https://github.com/user-attachments/assets/d8504db8-7555-4c41-adde-b93c9ce2a702)


Comparing the portable case to the original case you created, what features are you able/unable to access, what artifacts are unavailable in the portable case, etc?
* When it comes to portable cases, there are a few features that are unable to be accessed. There is no case dashboard, which displays the overview of the analytics, along with no access to raw evidence sources such as disk images or memory dumps. Portable cases cannot create any additional processing or add new evidence. It also cannot gain access to artifact rebuilding or access connections, timelines, or any advanced features that are included in the original case. 

***

## Task #2 – Create a Case in Oxygen Forensic Detective

Open Oxygen Forensic Detective and verify the license.

![image](https://github.com/user-attachments/assets/fd350e9f-d82e-4e56-9910-63ef73d328cb)

From the hamburger menu, select the hotdog dots button and create a new case.

![image](https://github.com/user-attachments/assets/9f34fc0f-bebc-416f-9600-f936c043ec5c)

Enter “Simple Investigation” for the case name.

![image](https://github.com/user-attachments/assets/f0d62a23-c129-4e10-9a42-da345d64b094)

Select “Import backup”.

Select the image file, then choose “Windows/macOS/Linux physical image” in the popup window. This will open Oxygen Forensics KeyScout.

On the Image window, select “Windows” as the OS and “All files, applications, system artifacts, passwords, tokens and RAM data” as the search profile. Then, select “Start Search”. Provide a screenshot of the search in progress with the image details visible.

![image](https://github.com/user-attachments/assets/fc8f7bf0-43df-4221-a276-f3c7cd0e7bac)

Once the search for artifacts has been completed, select the “Save” button.

![image](https://github.com/user-attachments/assets/d434176b-9a67-41c2-a920-fdeae934d7c9)

Select a location on the D drive. This is where the Oxygen-processed backup of the evidence will be stored. Again, this will take some time.

In Oxygen Forensics Detective select “Import backup” again. This time, navigate to the location listed in Oxygen Forensics KeyScout and select the ODB file.

![image](https://github.com/user-attachments/assets/63e43aed-7039-467d-b051-56cac4e16e78)

Proceed with the default settings. If you have any questions about any of the settings, refer to the slides as you may want to customize your import.

Select “Import”, and wait for the ODB file to import. The process of this can be checked in the notification center in the bottom right corner. At this time, feel free to close Oxygen Forensics KeyScout.

Once the ODB file is successfully imported, take a screenshot of the left pane fully expanded to show the details of the image.

Go to the extraction and select the “Save important data to a backup” button. In the menu, select “Exclude irrelevant data”. Save the file to the D drive.

![image](https://github.com/user-attachments/assets/90b89a46-8e69-42d0-8930-e9cf6f73ebf5)

In what types of situations would you want to only save the Key Evidence for a portable case?


Once the export is complete, go to “Unassigned extractions” and import the OFBR file. Provide a screenshot once the import is complete.

Comparing the original case to the imported backup, what artifacts are available/unavailable, are there any features that cannot be used, etc?

***

## Task #3 – Create a Case in Autopsy

Open Autopsy.

![image](https://github.com/user-attachments/assets/d01aad57-f5f2-4229-816f-3a405a5ba68a)

Select “New Case”.

![image](https://github.com/user-attachments/assets/4a4b348f-ef5c-424e-bf9b-7a66a195e6ed)

Make the case name “Simple Investigation” and the base directory your personal folder on the D drive. Provide a screenshot of your case settings.

![image](https://github.com/user-attachments/assets/31a8c4f4-64b7-4c46-9667-d5c896243655)

Fill in the optional information as you wish.

Once the case has been created, the “Add Data Source” window will open.

Use the default setting for the host name.

![image](https://github.com/user-attachments/assets/27cef3f5-2d43-422e-817d-eed1a4bbb1a0)

Select the data source type as “Disk Image or VM File”, then browse to the path of the image file. Provide a screenshot of your data source details.

![image](https://github.com/user-attachments/assets/90a2d4bf-0baf-4cae-bfd1-3234a430a7bb)

![image](https://github.com/user-attachments/assets/16d53269-903b-4bfb-88b8-1e1078c3a89f)

Configure the ingest modules according to the screenshot below.

![image](https://github.com/user-attachments/assets/27b6a39d-6c3e-4638-a5a5-f42855ab3425)

Wait for the ingest modules to finish running. Remember, if the ingest stalls at the end, you may need to cancel the module due to errors. (Look to the slides for more information about this.)

Take a screenshot of the case once the ingest modules have been fully processed.


![image](https://github.com/user-attachments/assets/767a8298-3564-4979-ae78-6f6a14c17df0)


Once the case is fully processed, go through and tag 5 pieces of information (results or files) with the Bookmark tag (Right-click > Add result tag > Bookmark or Ctrl-B). A yellow symbol with a triangle pointed down will appear next to the item.

![image](https://github.com/user-attachments/assets/902407f3-df1f-4d16-9220-85c502e1aa52)

Select “Generate Report” from the top bar.

![image](https://github.com/user-attachments/assets/4b63ee2b-cf27-421d-a8e9-8d848a0d70f1)

Change the selection to “Portable Case” and click Next.

![image](https://github.com/user-attachments/assets/1bbcd453-cb76-4d02-89ee-cd21f83d60bb)

By default, the “Bookmark” tagged results will be selected, as well as all Interesting Items. Select “Finish” to create a portable case.


![image](https://github.com/user-attachments/assets/d247edc8-0692-4b74-9312-cc13608a2846)

Open the portable case and take a screenshot of all of the artifacts available.

Comparing the original case to the portable case, what artifacts are available/unavailable, are there any features that cannot be used, etc?
* Only five selected pieces of information and files were bookmarked, which meant I could only see those artifacts of data, no other data that could be found in the original case. There are also only raw evidence sources, so no access to full disk images, unallocated, or unpartitioned space. Portable cases do not have access to timeline or visualization tools for logs, as well as application history unless specifically bookmarked. File carving, keyword searches, and hash analysis are also unavailable in portable cases. 

***

### Task #4 – Reflect on what you have learned in this lab

In this lab, I learned how to utilize AXIOM Process, Examine, and Autopsy to create a complete case for the Simple Investigation lab download. I also learned how to create a portable case for each forensic tool, which is a partial copy of the complete database or file. Unfortunately, Oxygen is still not available for the class, so that has to be postponed for later. 










































































































