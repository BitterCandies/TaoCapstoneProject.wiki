> "BlackMatter is a ransomware-as-a-service (RaaS) affiliate program launched in July 2021. "The project has incorporated in itself the best features of DarkSide, REvil, and LockBit," according to the BlackMatter ransomware group. They typically attack Windows and Linux servers and frequently collaborate with initial access brokers (IABs) to facilitate further exploitation. IABs are financially motivated threat actors who profit from the underground sale of remote access to corporate networks." 

BlackMatter Target Cases:

* Multiple U.S. critical infrastructures
* Olympus (Japanese Tech Giant)

Summary
> Overall, there are a few important things to note about BlackMatter. The first is that it's a recent ransomware program. It launched in July of 2021 and while it's been a year since, it's still extremely relevant. This is what ransomware today looks like. It is not old and outdated, it is the here and now. Second to note is the fact that it uses **pre-compromised credentials**. The means it relies on credentials that have already been leaked somehow. Whether it be someone from inside the company giving away their credentials, or if the attackers used phishing tactics or social engineering. This means that it's more important than ever that all businesses teach all of their staff the awareness they need. BlackMatter also moves laterally by using network shares. This means that businesses should also prioritize the use of least privilege and network segmentation. 

Initial Access
> BlackMatter specializes in defense evasion, meaning that it focuses mostly on remaining either undetected on target systems or un-catchable. It starts by using pre-compromised valid user accounts to then exploit vulnerabilities on web servers.

Execution
> Utilizes Windows API by loading system DLLs like Kernel.dll and ntdll.dll. It also uses a WMI query like

`SELECT * FROM Win32_ShadowCopy`

> to find volume shadow copies.

Persistence
> BlackMatter utilizes RunOnce registry keys to add their malicious code to the list of programs that are meant to run every time a user logs into the device. If it runs every time the second the user logs in, the malicious attackers can maintain their presence.

Privilege Escalation
> It also uses CreateRemoteThread and other API functions to add shellcode to the svchost.exe process with SYSTEM privilege. It will also copy access tokens from the explorer.exe process.

Defense Evasion
> BlackMatter may use various methods like stopping services or modifying registry keys to stop security controls. This would be as simple as killing the Windows Defender service and shutting off its registry key. Remember from above that registry keys may be used to run the program at start. So if the attackers modify the registry key, they can disable security services from running at start.

> They use a special code to detect debuggers. If they find any program running in debugging mode, the BlackMatter service will crash itself so it can't be analyzed. It uses the ZwSetInformationThreat routine, a routine that sets the priority of a thread. It can then use HideThreadFromDebugger to stop debuggers from receiving events from threads that have that API called on them.

> Windows User Account Control (UAC) deals with privilege escalation and BlackMatter bypasses UAC by using CMSTPLUA Component Object Model (COM) and the COM Elevation Moniker. It uses the Microsoft Connection Manager Profile Installer (CMSTP) interfaces like CMLUAUTIL and CMSTPLUA to bypass UAC.

>It will additionally obfuscate and/or deobfuscate files it may find to make it difficult to analyze.

>BlackMatter will modify the Windows Registry to conceal configuration information. It deletes PROXYSERVER and PROXYOVERRIDE registry keys. It also changes the wallpaper to the ransomware indicator of compromise. The wallpaper leads to a text file that tells the user exactly what happened.

>BlackMatter is considered double extortion ransomware like DarkSide because it not only encrypts your data files to stop you from using them, but it also steals those files for itself, so that it can threaten you with their release if you don't pay the attackers. The BlackMatter ransomware group demands $5.9 million to decrypt files.

![BlackMatter1](https://github.com/BitterCandies/TaoCapstoneProject/blob/main/blackmatter1.png)

![BlackMatter2](https://github.com/BitterCandies/TaoCapstoneProject/blob/main/blackmatter2.png)

![BlackMatter3](https://github.com/BitterCandies/TaoCapstoneProject/blob/main/blackmatter3.png)

>The ransomware will execute the following command to get full access to the drive for encrypting files and other things.

`icacls "<DriveLetter>:\*" /grant Everyone: F /T /C /Q`

Credential Access
>After accessing a system and elevating privileges, BlackMatter will take additional credentials using the Local Security Authority Subsystem Service (LSASS).

Discovery
>Query Registry - The ransomware queries the value of MachineGuid in the HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography to keep track of all infected machines and avoid overlapping its presence on a single machine.

>Process Discovery - BlackMatter uses NtQuerySystemInformation function to find processes in the system. This is to find the explorer.exe and duplicate its token (as mentioned above).

>System Service Discovery - It uses EnumServicesStatusExW to list the running services.

>Overall, BlackMatter combs through the entire system to get a feel for what its victim has on that device. It goes through other things like File & Directory, Remote System, and System Information discovery.

Lateral Movement
>BlackMatter will additionally list network shares using srvscv.NetShareEnumAll MSRPC to discover the shares via SMB. This not only allows it to encrypt all found shares but use them to find the other devices the shares are connected to and move across the network.

Command and Control (C&C or C2)
>The ransomware encrypts the data sent to the command and control server by using AES, and attackers often attempt to mimic real traffic to hide their actions.

Exfiltration
>BlackMatter uses HTTP POST requests for when the collected data is being exfiltrated to the C2 server.

Impact
>BlackMatter uses Salsa20 to encrypt files and RSA to encrypt Salsa20 keys. There is no public BlackMatter ransomware decryption tool at this point.

>The ransomware attacks use COM to delete volume shadow copies to prevent the recovery of a corrupted system.

* Source - [Picus Security](https://www.picussecurity.com/resource/blog/blackmatter-ransomware-analysis-ttps-and-iocs )
* Unreferenced, yet a deeper look into BlackMatter - [InfoSec Institute](https://resources.infosecinstitute.com/topic/a-full-analysis-of-the-blackmatter-ransomware/)