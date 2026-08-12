# CSC400-321-Backup-Tool
### Summary
The 3-2-1 Backup Automation Tool is a lightweight Windows desktop application that automates the 3-2-1 strategy. It creates a full disk image of the C: drive using Window’s built-in wbadmin utility, encrypts the image locally, and uploads it to any S3-compatible cloud storage provider. Additionally, our tool runs silently from the Windows system tray and can be scheduled to run automatically using Windows Task Scheduler.  

 

## Installation 

Step 1 – Clone the project repository from GitHub 

Step 2 – Install all required Python packages: pip install -r requirements.txt 

Step 3 – Add Required Image Assets in the project root directory 

Step 4 – Run the application as Administrator 

 

## Running the Application 

To start the application, run the following command from the project root directory in an administrator terminal: python tray_ui.py 

Before launching the application, a secondary drive with enough free space to save a full copy of the contents of the C: drive must be connected to the computer. The drive cannot be mounted as a shared drive. An existing backup on the drive will be overwritten.  

On first launch, the application will detect that no configuration file exists and automatically open the settings window. Complete all four tabs before saving: 

Credentials – enter your cloud storage access key, secret key, bucket name, region, and endpoint URL 

Storage – Select your external drive from the dropdown menu 

Schedule – Set up a backup time or leave on Manual 

Notifications – Optionally configure email alerts 

After saving, the application minimizes to the system tray. Right-click the tray icon to access the following menu options:  

Run Backup Now – Immediately starts the full backup pipeline 

Settings – Opens the settings window to modify saved configuration 

View Logs – Opens backup_log.txt in the default text editor 

Exit – Closes the application 

 

## Tray Icon Tooltip 

Hovering over the tray icon displays the current backup status, the last backup timestamp, and the next scheduled backup time.  



## Core Code Modules Overview 

The following is a brief description of each module in the project: 
- tray_ui.py: Main script for running the program, runs the program
- scheduler.py: Manages the scheduled task
- scheduled_task.py: Script called by the Task Scheduler to start a backup
- storage.py: functions for interacting with the cloud sotage API as well as encryption/decryption
- email_notify.py: Email notification handler
- WBAdmin_Script.py: runs backup using wbadmin