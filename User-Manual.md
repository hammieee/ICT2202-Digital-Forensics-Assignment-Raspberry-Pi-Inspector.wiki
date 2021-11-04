# Installation
The RPI Inspector is written in Python 3, you will need to have a working Python (version 3.7 or later) on your machine.

Note that
- Windows is not supported.


## Prerequisite 
1. Linux VM with dd, utmpdump, zcat, pip3
    - The VM used in this manual will be Kali VM
2. pip3 install fpdf
    - If your VM is not installed with pip3, you will need to install it
        - sudo apt-get update (Ubuntu)
        - sudo apt update (Kali Linux)
        - sudo apt-get install python3-pip (Ubuntu)
        - sudo apt install python3-pip (Kali Linux)
3. RPI SD card


## How to start
Step 1: Plugin SD card into the VM</br>
Step 2: Copy the RPI inspector code (main.py and generatepdf.py) into the VM</br>
Step 3: Run the RPI Inspector (main.py)
- Option 1
    - Disk imaging
- Option 2
    - Mounting the RPI image
- Option 3
    - Intro the content page of each pdf
    - 3.1 Generate all time
    - 3.2 Generate specific day/period
      - 3.2.1 Generate specific period
      - 3.2.2 Generate specific day
    - 3.3 back to main menu
- Option 4
  - Exit
    - Choose to umount or not