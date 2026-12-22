Windows Basics – TryHackMe Notes
Path: Pre Security → Operating Systems Basics
Room duration: 45 minutes
Lab OS: Windows Server 2019
1. Introduction
Windows is a widely used operating system developed by Microsoft.
- Early Windows computers used MS-DOS, a command-line-based system.
- Windows 1.0 was released in 1985.
- It introduced a graphical user interface (GUI) with windows, menus and mouse controls.
Learning objectives:
- Navigate the Windows GUI.
- Browse and organize files.
- Configure system settings.
- Monitor system performance.
- Understand basic Windows security.
2. Authentication and User Accounts
Authentication is the process of verifying a user's identity before granting access to a system.

Windows commonly uses three account types:
Account	Description
Guest	Restricted account for temporary access
Standard	Everyday account with limited permissions
Administrator	Privileged account with full system control
Authentication methods include passwords, PINs and other verification methods.
3. Windows Desktop
The Desktop is the main workspace displayed after logging in.
Main components
Component	Function
Desktop Icons	Shortcuts to files, folders and applications
Start Menu	Access applications, settings and power options
Search	Find applications, files and settings
Task View	View and switch between open windows
Taskbar	Access pinned applications and system tools
Network & Audio	Manage network and sound settings
Date & Time	Access calendar and time settings
Notifications	Display system and application notifications
Start Menu
The Start Menu is accessed through the Windows icon on the taskbar.

It provides quick access to:
- Applications
- Settings
- Files and folders
- User options
- Power options
4. Built-in Windows Applications
Application	Purpose
Notepad	Edit text files
File Explorer	Browse and manage files
Calculator	Perform calculations
Paint	Basic image editing
5. System Information
The About your PC section in Windows Settings displays information about the computer.

Important specifications include:
- Device name
- Processor
- Installed RAM
- System type
- Windows edition
- Windows version
6. File Exploration and Management
Windows uses a hierarchical folder structure, meaning folders can contain other folders and files.

Common directories:
- Desktop
- Documents
- Downloads
File Explorer
File Explorer is the built-in Windows tool used to browse, organize and manage files and folders.

Example of a Windows file path:
C:\Users\Administrator\Desktop\TryHatMe Onboarding


File path: The location of a file or folder within the directory structure.
7. Updating Applications
Keeping the operating system and applications updated helps maintain security and stability.

Updates commonly include:
- Security patches
- Performance improvements
- Bug fixes
Windows Update
A built-in tool that updates Windows, native applications and security features.

Third-party applications may update through their own mechanisms or by downloading a newer installer.
8. Installing and Uninstalling Applications
Installation methods
1. Microsoft Store
2. Trusted vendor websites
3. .exe installer files
4. .msi installer files
Note: Microsoft Store is not available by default on Windows Server.
Uninstallation methods
- Microsoft Store
- Add or Remove Programs in Settings
- Control Panel
- Application's built-in uninstaller
9. Windows Settings vs Control Panel
Windows Settings	Control Panel
Modern configuration interface	Legacy management interface
Centralized system settings	Traditional administrative tools
Manages devices, personalization and security	Provides access to older configuration options
Both allow users to modify system preferences.
10. Task Manager
Task Manager monitors running applications, background processes and system performance.

It contains five main tabs:
Tab	Function
Processes	Running applications and background processes
Performance	CPU, memory and network statistics
Users	Logged-in users and resource usage
Details	Technical process information, including PID
Services	Windows services and their status
PID (Process Identifier): A unique identifier assigned to a running process.
11. Windows Security
Windows Security is the central dashboard for managing built-in Windows protection.

It has four main sections:
Section	Purpose
Virus & Threat Protection	Detects and removes malicious software
Firewall & Network Protection	Controls incoming and outgoing network traffic
App & Browser Control	Protects against potentially unsafe applications and websites
Device Security	Provides hardware-based security protections
Custom Scan
A custom scan allows users to scan a selected file or folder.

The lab demonstrates scanning the TryHatMe Onboarding folder.
EICAR Test File
EICAR is a harmless test file used to verify antivirus detection.

It is not an actual virus.
12. Windows Defender Firewall
Windows Defender Firewall protects a computer from unauthorized network traffic.

It monitors network connections and applies rules to allow or deny traffic.
Network Profiles
Profile	Purpose
Domain	Organizational domain networks
Private	Trusted networks, such as home networks
Public	Untrusted networks, such as public Wi-Fi
Firewall Rules
- Inbound Rules: Control incoming network connections.
- Outbound Rules: Control outgoing network connections.
- Connection Rules: Define connection security requirements.
13. TryHackMe Lab Answers
Room completed – 100%
Task 2 – Exploring the Windows Workspace
Question	Answer
Device name	TryHatMe
Installed RAM	4.00 GB
Windows Server 2019 version	1809
Welcome.txt flag	THM{welcome_to_tryhatme!}
Task 3 – Configuring and Securing Windows
Question	Answer
TryHatMeWelcome installation flag	THM{your_first_day!}
Country or region	United States
Currently logged-in account	Administrator
Affected file name	tryhatmemaldoc.txt
Task 4 – Conclusion
No answer needed.
14. Important Terminology – Quick Revision
Term	Meaning
GUI	Graphical User Interface
CLI	Command-Line Interface
Authentication	Verifying user identity
Authorization	Determining access permissions
File Explorer	Tool for managing files and folders
Windows Update	Updates the OS and security features
Task Manager	Monitors processes and system performance
PID	Process Identifier
Firewall	Controls network traffic
EICAR	Antivirus detection test file
Inbound	Incoming network traffic
Outbound	Outgoing network traffic