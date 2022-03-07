
# 01/17/2022 - Accessing the textbook

The listed textbook was provided via Google Doc in the form of a link: [Complete A+ Guide to IT Hardware and Software](https://cobalt.champlain.edu/login?url=https://learning.oreilly.com/library/view/-/9780134393193/?ar&orpq&email=%5Eu
). This link was then copied by selecting the link and holding down the Ctrl key while also pressing C. Once copied, the link was pasted into the Google Chrome search bar using Ctrl + V. This search was entered using the return key, bringing up the O'Reilly website. To access the textbook from there, log in using a Champlain College account. The textbook will automatically open. 


# 01/20/2022 - Remote Access to Skiff 100

The purpose of this lab was to achieve remote access to the computers in Skiff 100. As I had not previously accessed my cyber account, the first step was resetting the password through welcome.champlain.edu. Using my regular Champlain email login, I was able to reset the cyber password. I then located my assigned workstation on a chart located on Canvas. 

To gain access to the virtual machine, I went to viewportal.champlain.edu and selected the "VMware Horizon HTML Client" option. I logged in using my Champlain credentials and chose "Remote Student VDI." This launched a temporary Windows Virtual Machine through Champlain's network. I opened CMD and followed the ping command with the assigned workstation number to find the IP address of my workstation. Within the VM I opened the Remote Desktop application. After selecting more options, I was able to enter the IP address and my cyber account name prefaced by "cyber\". I then connected and entered my cyber credentials. A Windows security warning appeared which I dismissed by selecting "yes." 
This opened the VM desktop which I screenshotted along with the notepad and IP address as evidence of completion. 

Overall, all the steps and commands that went into accessing the VM will be useful to be going forward aside from the password reset section as that has been completed. Prior to this lab, I would not have known how to access the VM which is a necessary skill for this class. The ping command is something I had never used before and it is interesting to learn more about it. This lab did not have a large number of noteworthy definitions. 

I ran into issues when resetting my password and through troubleshooting was able to solve them. My main issue was that I did not read the instructions carefully enough and missed the domain switch to cyber. Once I realized this, it was easy to reset the password. Another issue was that the viewportal site was frozen on the loading screen. I reset my browser and it loaded afterward. The only other issue was a formatting problem in which my virtual desktop appeared differently than that of the example so I needed to separately display the IP address in CMD before screenshotting. 

# 01/24/2022 - Creating a Virtual Machine

The goal of this lab was to create a virtual machine on the Skiff computers through remote access. I began by following the steps of the previous lab to gain remote access to my assigned workstation in Skiff. In this lab, however, I skipped the initial step of going through the Remote Student VDI as my laptop was already connected to the Champlain network. Once on the Skiff desktop, I launched File Explorer and the X drive. 

From here, I opened the VMS folder, then the Fall2021 folder, and from this folder copied the VM folder "win10-pro-f17-fastv2". I pasted this folder onto the C: drive on the Skiff computer. Once downloaded, I opened VMWare and selected "open a virtual machine." Through this, I opened the folder that I pasted onto the C: drive and imported it into VMWare. After the import process was complete, I selected power on this virtual machine. Once powered on, I opened Notepad to record my submission. 

As with the previous lab, the end result will be useful going forward in this class as well as generally for people in this industry. This kind of access is necessary for other labs. The only issue I had in this lab was in long loading times and VMWare freezing during the last step. this required me to exit out of the Skiff computer and access it again. After doing this, VMWare functioned properly. This was a foreseen possibility so it did not create much concern over the success of the lab. 

# 01/27/2021 - Data Types and Representations 

To create a file for this lab, I used Google docs and placed the poem "The Old Astronomer" into it. I then downloaded this file in three formats: Mircosoft Word, Plain Text, and PDF. With these files created, I went to an online [hex editor](https://hexed.it/) and opened the files. The text of "The Old Astronomer" was only visible in the data of one file type, this being plain text. I explored some of the features of the hex editor, including its search bar and data inspector. The search function allows the user to sort by data type depending on what has been entered, ruling out certain types that do not qualify. Using the data inspector, binary values can be adjusted through a series of circles that can be filled in or left empty to create 1 or 0 respectively. Additionally, I examined a .jpg of the Champlain logo as hexadecimal data. Within this code was a message as well as the origins of the image. 

This lab highlights the importance of file types and data at their base levels in hexadecimal. One interesting concept is how the hex editor reads all data the same, regardless of file type, allowing for some files to show more than others in the hexadecimal code. I had no technical issues during this lab so no troubleshooting was necessary. 

# 01/31/2022 - The CPU

The purpose of this lab was to gain a deeper understanding of how a CPU functions. It was done using a [CPU simulator](https://teachsim.files.wordpress.com/2021/06/cpu-os-simulator-7-5-50-msi.zip) that represents the ways a processor moves data, performs arithmetic, comparisons, and more. 

To begin, I installed the CPU simulator on my computer. From here, I followed the set lab exercises to experiment with the various functions available. The first task was creating a program name and base address (100). I entered instructions under the "add new..." tab to move data (the number 5) to a certain register (R00). Executing this instruction resulted in this move. I repeated this with a different value and register, then used the add function to combine the two. Building on this, I created a program that added the numbers and moved the result to its own register. 

The final step was utilizing the compare instruction to compare the two equal numbers in registers R04 and R05, which checked off the SR status flag Z, meaning the two numbers are equal. 

This lab is important in building up foundations and understanding the basics of what a CPU is capable of. It was interesting to see that even at a basic level, programs are capable of a lot and can do many things quickly. I had no issues of note in this lab so no troubleshooting was necessary. 

# 2/10/2022 - Processes 

This entry covers two labs: exploring processes and accessing data in memory. In the exploring processes lab, the purpose was to gain a deeper understanding of how threads and processes operate in Windows systems. To begin, I launched the Process Explorer. This was the most important necessity for this lab as it displays all running processes. It displays information including ID number and PID (process ID). 

Digging deeper, I ran the alarm clock program and examined the information this produced. Threads are a part of processes, with one or more associated with each process. It is a basic unit in the operating systems processor time. I examined the threads associated with time.exe and recorded the TID and start address of one thread. Every thread has its own stack (a region of memory where data can be added or removed) and the stack for the thread I looked at was also examined. Additionally, I looked at the process tree for Mircosoft Edge and explored what occurred when different sites were running. 

In the accessing data memory lab, I used volatility to view memory contents. To begin, I downloaded a zip file containing the volatility program and an example memory file. I unzipped and extracted the contents of this file. I opened the command prompt inside the folder. I ran the command dir which opened a list of the files and folders in the directory. From here, I used the volatility tool to extract data using the command "vol.exe  -f xp-laptop-2005-07-04-1430.img pslist". This produced a list of running processes, giving details such as PID and Hnds (Handles). The offset, also included, is the specific area of the memory where the process is located. I recorded a variety of information on the Firefox process. I also ran the "procdump" command which allows for extracting a process from the memory. This is used in investigations. 

There were no technical issues in either of these labs. Both labs are necessary for improving understanding of how to examine and understand processes running on a computer. These skills are important for cybersecurity and digital forensics.  




# 2/14/2022 - Hard Drives (RAID)
The goal of this lab was to gain knowledge about mass storage. RAID (Redundant Array of Independent Disks) has several types. this lab focused on RAID 0, 1, 5, and 10. I utilized a [RAID calculator](http://www.raid-calculator.com/default.aspx) to make calculations of what different sizes of each variety will create. For a variety of different requests for both storage and read/write speeds, I calculated what RAID level, number of drives, and drive capacities would be necessary.  I then answered some research questions on SSDs, hard drives, SAN, and NAS. I additionally learned about fragmentation and defragmentation. 

There were no troubleshooting issues in this lab. It gave me a deeper understanding of how RAID is used and the effect different types have on fault tolerance, storage, and speed. I now understand the benefits of different types. 


# 2/17/2022 - Partitions 

The purpose of this lab is to familiarize students with accessing tools used to set up, examine, and fix drive partitions and file systems. This lab was done on Windows. To begin, I opened the Disk Management program and discovered my laptop has 3 partitions on its drive. After viewing this, I opened a virtual machine for the following section. I opened CMD as an Administrator and ran "DISKPART". Within this tool, I typed "list disk". Throughout this process, I recorded results through snips. List disk listed all physical discs on the virtual computer. I then typed "list volume" which revealed information such as volume, drive letter, file system, and more. 

I typed "uniqueid disk" to find the disk's GUID. _GUID_ stands for Globally Unique IDentifier which is a 128-bit identifying number that is unique to each device. I then tested the tool "chkdsk" which detects issues with the drive. Windows found issues with the drive of the VM, warning that the Volume Bitmap was incorrect. It advised scanning to find problems and repair them. 

Drive repair is an important aspect of cybersecurity so understanding these tools is necessary. Each one serves its own vital purpose in troubleshooting and understanding what you're working with. Without these, a technician would be going in blind and would have more difficulty sourcing the issue. 


# 02/28/2022 - [Hardware: Selecting Compatible Parts](https://docs.google.com/document/d/1u9qubLLj3PUqCC7ooJ4ejWpPnSJTI3ggY-MR5o3xXss/edit?usp=sharing) 

The major goal of this lab is to improve understanding of components and their specifications to ensure compatibility. In this lab, I researched a list of components for a hypothetical PC build. This included a CPU, RAM, GPU, Secondary Storage, Power Supply, and an Operating System. These pieces were matched to the provided [motherboard](https://us.msi.com/Motherboard/Z590-A-PRO/Specification). For each section, a series of questions mainly focusing on the specifications of each piece was asked. Information was collected from New Egg and Best Buy which are both sources of PC components. The final PC setup is as follows: 
**CPU**: Intel Core i5-11600K Core i5 11th Gen Rocket Lake 6-Core
**RAM**: Neo Forza FAYE SRank 32GB RAM
**GPU**: PNY - GeForce GT1030 2GB PCI-E 3.0 Graphics Card
**Secondary Storage**: TB HDD
**Power Supply**: 750W power supply
**Operating System**: Windows 11 Home

This lab helped me understand how complicated a PC build can quickly become as each piece must be compatible with an increasing web of other components that all have their own demands. Even in an imaginary PC, there is so much to take into consideration. This lab contributes to the following lab, bringing me an awareness of what to consider when selecting components. 


# 03/01/2022 - [System Integration](https://docs.google.com/document/d/15pflDroPyIrYY9zJ_yH1EGl88diGgYqg7nxrF5nXA2M/edit?usp=sharing)

This lab is designed to build on the skills developed in the previous lab allowing for an improved understanding of what makes components compatible. I used the online tool "system builder" from [pcpartpicker](https://pcpartpicker.com/) to confirm compatibility throughout this lab as well as a format in which to produce finished parts lists. The components included in each PC build were the CPU, the CPU cooler, the motherboard, memory, storage, a GPU, a case, the power supply, and an operating system. The first goal was to create a PC capable of running Photoshop Elements, which has lower requirements, for less than $1,000. The final cost of my build was $747.45. The main things I looked at were compatibility with other parts as well as the requirements of Photoshop Elements. things like brand were less important, however, I did opt for cheaper options to stay within budget. I then modified this system so that it would be capable of running Lumion, a rendering software with more demanding requirements. This new build resulted in a price increase of more than $1,000. 

In the next section of this lab, I explored the cost increases that result from changing the RAID used. In this, I found the price increased with the type of RAID, with RAID 0 being the lowest. My numbers were impacted by my choice in drives, however. If I had opted for a more similar and consistent brand and quality level, I think this increase in price would have been more consistent and noticeable. This likely accounts for the decrease in price for RAID 10. My RAID 10 setup actually resulted in a warning about compatibility as there was an improper amount of drive bays. 

The objective of section 3 of this lab was to recreate a Dell computer to save money. The original Dell was $1,509 while my final build was $1,082. My main issue in trying to recreate the Dell system was size. the compact mini case of the original is not something available to an independent build so a compromise was necessary. I went with a mini ITX tower case which was still significantly larger than the original. Other issues in replication involved getting exact specifications to line up in ports as well as in the brand. One thing to note is my build does not include some of the accessories of the original such as a mouse and keyboard. 

In part 4, I created a PC capable of running the Sims 4, which is not an overly demanding game but one I personally enjoy. The computer I created can handle the preferred requirements of this game. It costs just under $1,000 and features many of the same components I used in previous builds. Finally, I reviewed price trends in monitors and graphics cards. I found that monitors appear to be far more consistent in cost while GPUs vary wildly. 

By being able to find compatibility, my understanding of specifications and requirements was improved throughout this lab. I gained knowledge of resources where I can compare parts, find prices, and learn specs for a variety of components which is helpful for both building PCs and broadened computer knowledge.  

# 03/07/2022 - System Administration Tools 

In this lab, I explored the functions of a variety of Windows Sysinternals tools. Using a VM, I began by downloading and unzipping the zip file of Sysinternals tools. After this was done, I opened CMD as an administrator. The first command I ran was `psinfo`. This command produces information on the system such as processor amount and speed. The next tool I ran was `PsList` which displays process information for running programs. Along with this, I ran `PsList /?` which provided information on the PsList program itself. When a hard copy of the information given by PsList is needed, the command `pslist > %userprofile%\desktop\processes.txt` can be used to export the information to a text file on the desktop. This can be used to compare before and afters of running programs. I experimented with this tool by running Excel and comparing the before and after outputs. 

The tool `du /?` provides help for using Sysinternals tools. It displays different switches that can be used which are a dash with a letter following a command that begins with du. The given example is the command `du “c:\Program Files\*”` which has no switches. This command runs du against the Program Files. Using the switch "-v" after this command shows the size of all subdirectories. 

In the following section of this lab, I focused on autoruns that run at startup. `Autoruns64` displays information about programs running at startup. I examined a non-Mircosoft program, KeyAccess. I learned that this is used to manage simultaneous users on the VM. I tested 2 additional tools: `whois` and `bginfo`. Whois displays the registration record of the domain. Bginfo displays relevant information about the computer as the background so it can be ascertained as soon as the user logs on. This is useful for someone maintaining several computers. 

The only troubleshooting necessary was due to the original link for Sysinternals being incorrect. This link did not contain all the tools that it should have, so to resolve this I downloaded sysinternals from the original source website instead of the provided link. This lab was useful for learning about the various free tools made available to Windows users and some of the more common uses of them. Some, such as autoruns64, can be used to troubleshoot on a computer that's having issues, so they are very useful. 


