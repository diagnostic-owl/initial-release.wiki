
# Introduction
This architecture holds for both the prototype and finished product.  In the prototype, we use a smart phone while the finished product uses a Raspberry Pi.
# System
![overall system](https://github.com/diagnostic-owl/initial-release/blob/main/images/system1.png)
The prototype implementation uses the Android phone and is a very basic implementation.  The final implementation uses the Pi.
## Board
1. Android Phone
2. Raspberry Pi board

## Language
Phone: C++/Java
Board: C++/C

## external interfaces
Interfaces to this system
    • PC (on counter): PC to store data, print report, Billing system via API interface, Financial system
    • Printer (attached to USB port): Print report.
    • Cloud (storage): All data (including billing) for this system.
    • UPS/Inverter for Battery backup (in the case of Android phone, this i/f will use the same USB port for charging)

# Future
The following functionality will be addressed in the future.
    • PC based storage, analysis and management capability:  This will allow the <something> system to be slaved to a PC based system for further processing, reporting and printing.
    • Analytics on cloud (analyze data stored in cloud).
# Sub-systems
![Sub Systems](https://github.com/diagnostic-owl/initial-release/blob/main/images/sub1-arch1.png)
## Front end GUI
Controls the functionality.  It allows for configuration, setup, starting and ending the whole process.  It exists ONLY if a smart phone is there.
Disabled in the main release by default.
### Functionality
    • Starting, stopping and recovery from anamalous situations.  The key is to ensure data is safe
    • configuration of the system including whether analyzed data is printed to the attached printer or not 
    • Captures basic data about the user including: Name, phone number, Unique id, GPS location, address.
    • Controls various functions as listed in the interface below.
### interface
To
### Coordination: It tells the system to:
    • restore data in case of anamalous failures.
    • start processing the inserted test tube
    • upload analyzed and user data to the cloud
    • delete past data
### prototype release
Android interface for getting data, config.  PC does not exist.

## Coordination
This sub-system coordinates and ensures that all the required functionality is implemented.
### Functionality
* Setup and shutdown of the various components.
* Create directory for user and store user data there.
* Trigger camera to take pictures.
* Control the processing and analytics.
* Create report and send to printer
* Control upload to cloud
* control API calls from PC
* Check for anamalous conditions and respond to that: We must ensure that the act of taking pictures and storing on SD RAM is uninterrupted because we cannot take another sample in case of an anamalous situation.

### Interface
GUI: get trigger to perform various actions as above.  Update GUI for display of result.
Camera: Take picture and store in SD Card + frequency of pics + number of pics.  Get the directory of stored pictures
Analytic: pass the directory.  Trigger the analysis, get notified when done.
API: update remote system via API.  Tell API to print report.  Control by remote system.
Cloud: give a list of zipped directories to be uploaded and stored with the data of how to store
prototype release
Startup & Shutdown is as per android.
Anamalous condition checking & recovery not implemented.
## API
Not implemented
## cloud, communications
Is triggered by the coordination sub-system and it essentially takes all files and stores them on the cloud.  Also deletes files locally once storage is validated.

### Functionality
Moves all data related to one person from the board to the cloud.  Deletes the data once moved.
### interface
Triggered by the coordination subsystem.
Reads from SD Card, uploads to cloud, validates and deletes files from SD Card.
### prototype release
Not implemented.  Here the report and data is mailed to an e-mail id.  Data is then deleted from the SD Card.
## Camera
Controls the camera subsystem including setup etc.,
### Functionality
Input: Frequency, directory, number of pics.
Takes pictures of the tube.  Async - Informs coordination subsystem on completion.
### interface
To coordination subsystem.
### prototype release
Cell phone camera & SD card is used.
## Analytics
This does the analytics and gives a yes/no.  The Analytics engine can be swapped out with others.
### Functionality
Processes images in parallel to the camera taking pics.  This analytics continues till either there is an unambiguous Yes/No or all images are taken.
Operates async.
### interface
From coordination.  Input:  directory of images, frequency of images taken, tot number of images
### prototype release
Full implementation.  Though the analytics engine will operate sync, not async.

## API
All functionality of Gui can be sent.  Also the data (images, state information) is exchanged with API.  Some APIs can be sync, some async.

### Functionality
All functionality of GUI.
Some functionality of coordination.  If API is used, then local GUI is disabled.
We need API registration capability.
### interface
Via LAN to a remote PC. PC will have an app (windows currently) running on it that will authenticate and manage the box.
To coordination sub-system.  If there’s a remote app then GUI is disabled and 
### prototype release
Not implemented. The android implementation is stand-alone.

## Reporting
Basic report that can be mailed, WhatsApp’d or printed for the customer.

### Functionality
Take user data, analytics results and produce a report.
### interface
Coordination gets all info together as a csv string and passes to report.
Configuration involves setting up the page for reporting.  This information is provided from the GUI to the Reporting sub-system.
### prototype release
Basic report produced (probably a csv file) and mailed to owner of phone.