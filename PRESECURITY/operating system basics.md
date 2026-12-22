Operating Systems Basics – TryHackMe Notes
Room 1: Operating Systems – Introduction
1. What is an Operating System (OS)?
An operating system is system software that manages computer hardware and software resources and acts as an interface between the user and hardware.

Examples: Windows, Linux, macOS, Android and iOS.
2. Core Functions of an OS
- Process Management: Manages running programs.
- Memory Management: Allocates and manages RAM.
- File Management: Organizes files and directories.
- Device Management: Controls hardware devices.
- Security Management: Manages user access and permissions.
- User Interface: Allows users to interact with the computer.
3. Types of Operating Systems
Type	Purpose
Desktop OS	Personal computers and laptops
Server OS	Managing servers and network resources
Mobile OS	Smartphones and tablets
Embedded OS	Dedicated electronic devices
Real-Time OS	Time-sensitive operations
4. GUI vs CLI
GUI	CLI
Graphical User Interface	Command-Line Interface
Uses icons and menus	Uses text commands
Beginner-friendly	Requires command knowledge
Example: Windows Desktop	Example: Linux Terminal
Room 2: Windows Basics
1. Windows Workspace
- Desktop: Main workspace containing files, folders and shortcuts.
- Taskbar: Provides access to applications and notifications.
- Start Menu: Accesses applications, settings and power options.
- Search: Finds files, applications and settings.
- Task View: Displays currently open windows.
- File Explorer: Manages files and folders.
2. Windows User Account Types
Account	Permissions
Guest	Minimal permissions
Standard	Everyday tasks and personal settings
Administrator	Full system control and administrative permissions
Authentication: The process of verifying a user's identity through a password, PIN or other verification method.
3. System Information
The About your PC section provides information such as:
- Device name
- Processor
- Installed RAM
- System type
- Windows edition
- Windows version
4. File and Directory Structure
Windows organizes files using a hierarchical folder structure.
C:\
 └── Users
      └── Administrator
           ├── Desktop
           ├── Documents
           └── Downloads


5. Windows Update
Windows Update helps maintain system stability and security by providing:
- Security patches
- Bug fixes
- Performance improvements
- Operating system updates
6. Installing and Uninstalling Applications
Installation methods
- Microsoft Store
- Trusted vendor websites
- .exe installers
- .msi installers
Uninstallation methods
- Windows Settings
- Control Panel
- Microsoft Store
- Application's built-in uninstaller
7. Windows Settings vs Control Panel
Windows Settings	Control Panel
Modern interface	Legacy interface
Centralized configuration	Traditional administrative tools
Personalization and devices	Advanced system settings
8. Task Manager
Task Manager monitors system performance and running applications.
Tab	Function
Processes	Running applications and background processes
Performance	CPU, RAM and network usage
Users	Logged-in users and resource usage
Details	Technical information about processes
Services	Running and stopped services
PID: Process Identifier, a unique identifier assigned to a running process.
9. Windows Security
Windows Security is the central dashboard for built-in Windows protection features. Pasted text.txt

Feature	Purpose
Virus & Threat Protection	Detects and removes malicious software
Firewall & Network Protection	Controls network traffic
App & Browser Control	Protects against potentially unsafe content
Device Security	Provides hardware-based protection
Types of Antivirus Scans
- Quick Scan: Checks common areas where threats may exist.
- Full Scan: Examines the entire system.
- Custom Scan: Examines selected files or folders.
10. Windows Defender Firewall
A built-in firewall that monitors incoming and outgoing network traffic according to defined rules.
Firewall Network Profiles
Profile	Used for
Domain	Organizational domain networks
Private	Trusted networks, such as home networks
Public	Untrusted networks, such as public Wi-Fi
Firewall Rules
- Inbound Rules: Control incoming connections.
- Outbound Rules: Control outgoing connections.
- Allow: Permits a connection.
- Block: Denies a connection.
11. EICAR Test File
EICAR is a harmless test file used to verify whether antivirus software can detect test threats.

It is not an actual virus.