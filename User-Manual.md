# Installation
The RPI Inspector is written in Python 3, you will need to have a working Python (version 3.7 or later) on your machine.
Do note that Windows OS is not supported.

## Prerequisite 
1. **Linux VM** with basic Linux commands such as dd, utmpdump, and zcat. The VM used in this manual will be Kali 2021.2 VM.
2. In the Linux VM, run the following command to **install fpdf package**.
<br> `pip3 install fpdf`
<br><br> If the pip3 package is not installed on your VM, you may install it with the following commands.
   - For Kali:
<br> `sudo apt update`
<br> `sudo apt install python3-pip`
   - For Ubuntu
<br> `sudo apt-get update`
<br> `sudo apt-get install python3-pip`

3. RPI SD card

## How to start
#### Step 1: Insert SD card into the VM  

#### Step 2: Copy the RPI inspector code (main.py and generatepdf.py) into the VM  
There are two python files for RPI inspector, which are main.py and generatepdf.py. 

Copy both files into the directory that you wish to save the RPI image and RPI PDF reports (e.g. /home/kali/Desktop). 

#### Step 3: Run the RPI Inspector (main.py)
In Linux VM, run the main.py with the command `python main.py`. 

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/mainmenu.png"/>

You will see a few options available in the main menu of RPI Inspector. You may run the option from 1 to 4 for the whole imaging and report generating process. The details of running each option will be further described below.

## How to use

#### Option 1: Disk Imaging
This option is for imaging the RPI SD card. 

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option1_1.png" width="70%" height="70%" />

1. After choosing option 1, you will see a list of available block devices on your VM.
2. Enter the absolute path for the RPI SD card that you have inserted in step 1. In this example, the absolute path for RPI SD card is /dev/mmcblk0.
3. Enter the filename for the disk image to be generated. In this example, we will name the disk image as rpi_evidence.img. It takes some time to image your SD card.
4. After the RPI image is generated successfully, you may double check whether the SHA256 hashes for both SD card and disk image are identical.
5. You will see the RPI image is saved into your current directory (e.g. /home/kali/Desktop).
<br> <img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option1_2.png" width="50%" height="50%" />

#### Option 2: Mount Image
This option is for mounting the disk image that you have gotten from option 1. 

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option2_1.png" width="70%" height="70%" />

1. Choose option 2 in the main menu.
2. Enter the filename of the RPI image that you have generated from option 1. In this example, the RPI image is named as rpi_evidence.img.
<br> **Side Note:**
   - Please make sure this image is located at your current working directory (e.g. /home/kali/Desktop). 
   - Hence, if you have moved the image to other directory after generating it from option 1, you may need to move it back to your current working directory. 
3. Enter the sector size in bytes as well as the start sector of image 1 and image 2 based on the partition details displayed.
4. Mount the image that you wish to investigate. In this example, we will mount the image 2 to investigate the files in the SD card. You will see the "File System Mounted!" if you mount the image successfully.
<br> **Side Note:**
   - You can only mount one image at a time. For example, if you mount image 1 and followed by mounting image 2, the image 1 will be unmounted while image 2 will be mounted successfully.
   - Image 1 is for FAT32 partition. You can mount it with our RPI Inspector tool and explore the files on your own. You will not be able to generate PDF report if you mount this partition as the report generation feature is meant for investigating the configuration and log files in the Linux partition.
   - Image 2 is for Linux partition. You can mount it with our RPI Inspector tool and explore the files on your own. You can also generate PDF report if you mount this partition.
5. Enter 0 to go back to the main menu.

This option will create two subdirectories ("mbr" and "filesystem") under your current working directory (e.g. /home/kali/Desktop). The image 1 (FAT32 partition) will be mounted to mbr directory while the image 2 (Linux partition) will be mounted to filesystem directory.

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option2_2.png" width="70%" height="70%" />

#### Option 3: Generate Report
There are two options for generating the report, where you can generate report for activity from all time or from specific day/period. There will be 3 reports generated regardless of which option you chose. The details of the report, such as file name and file content are shown in the figure below. 

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/reportstructure.png"/>

**Option 3.1: Generate report for activity from all time**

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option3_1.png" width="70%" height="70%" />

1. Choose option 3 in the main menu to generate report
2. Choose 1 for the report type.
3. You will see three PDF files (PIReport_GeneralInfo.pdf, RPIReport_OtherInfo_AllTime.pdf and RPIReport_Syslog_AllTime.pdf) generated in your current working directory.
4. Choose 3 to go back to the main menu

**Option 3.2: Generate report for activity from specific period**

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option3_2.png" width="70%" height="70%" />

1. Choose option 3 in the main menu to generate report
2. Choose 2 for the report type.
3. Enter valid start date and end date.
4. You will see three PDF files (PIReport_GeneralInfo.pdf, RPIReport_OtherInfo_startdate_enddate.pdf and RPIReport_Syslog_startdate_enddate.pdf) generated in your current working directory.
4. Choose 3 to go back to the main menu

**Option 3.3: Generate report for activity from specific day**

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option3_3.png" width="70%" height="70%" />

1. Choose option 3 in the main menu to generate report
2. Choose 2 for the report type.
3. Enter valid and same start date and end date.
4. You will see three PDF files (PIReport_GeneralInfo.pdf, RPIReport_OtherInfo_date.pdf and RPIReport_Syslog_date.pdf) generated in your current working directory.
4. Choose 3 to go back to the main menu

#### Option 4: Exit
You can choose whether to unmount the image before exiting the program.

**If choose to exit without unmount the image:**

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option4_1.png" width="70%" height="70%" />

1. Choose option 4 in the main menu to exit.
2. Enter "y" when prompted to keep the image mounted.
3. You will see both mbr and filesystem directories are retained in your current working directory.
4. In this example, the filesystem directory is not empty because the image 2 is mounted while mbr directory is empty because image 1 is not mounted. You may also navigate to the filesystem directory and explore other files in the RPI SD card Linux partition.

**If choose to exit and unmount the image:**

<img src="https://github.com/hammieee/ICT2202-Assignment1-RPIInspector/blob/main/images/option4_2.png" width="70%" height="70%" />

1. Choose option 4 in the main menu to exit.
2. Enter "n" when prompted to keep the image mounted.
3. You will see both mbr and filesystem directories are removed from your current working directory.



