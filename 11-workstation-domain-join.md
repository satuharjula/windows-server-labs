# Joining a workstation to the domain  

## Installing and configuring a Windows workstation  

I logged in to WindowsServer_DC and WindowsServer_FileServer. In
Hyper-V I created a new virtual machine named WindowsClient. I chose
Generation 1, set 3072 MB of memory and enabled Dynamic Memory. I set
the hard disk size to 20 GB and selected Install an operating system
from a bootable image file. I also added 4 processor cores to the
virtual machine before starting it.  

### Installing Windows  

I started WindowsClient and ran a normal Windows 10 installation.
I selected Finnish language and time zone settings. I installed
Windows 10 Pro N for Workstations and created a local administrator
named Admin. I set up the workstation for organizational use ("Set
up for an organization"). I disabled the lock screen with the
gpedit.msc editor, because it causes usability problems in virtual
machines.  

### Configuring and testing the network settings  

On WindowsClient I opened Control Panel > Network and Internet >
Network and Sharing Center. On the left I selected Change adapter
settings, right-clicked Ethernet and selected Properties. I selected
Internet Protocol Version 4 (TCP/IPv4), clicked Properties and set
the following addresses:  

| Setting | Value |
|---|---|
| IP address | 10.208.0.40 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.208.0.1 |
| Preferred DNS server | 10.208.0.10 |
| Alternate DNS server | left empty |  

Since the network is 10.208.0.0/24, the usable IP addresses are
10.208.0.1–10.208.0.254. I checked the IP addresses of the other
machines and then chose 10.208.0.40 for WindowsClient.  

After configuring the network settings, I opened Command Prompt and
pinged 10.208.0.10 (WindowsServer_DC):  

<img width="289" height="125" alt="image" src="https://github.com/user-attachments/assets/952ddbd1-35c6-4a65-b27c-8750fbf7eaa3" />  

I also tested DNS with `nslookup haaga-helia.fi`:  

<img width="285" height="135" alt="image" src="https://github.com/user-attachments/assets/be3db96f-e878-4e17-979f-45679a07dc8b" />  

I then joined the workstation to the domain and named it
WinClient1-Harjula. Next, I ran `slmgr /skms kms.core.windows.net`
in Command Prompt with administrator rights, which tells the
slmgr.vbs tool where the KMS activation server is located. After
that, I ran the Windows activation request with `slmgr /ato`.  

### Moving the workstation to the correct AD container  

On WindowsServer_DC I opened Server Manager > Tools > Active
Directory Administrative Center. I found the workstation in the
Computers container and moved it to Resources > Desktops. I then
restarted the Windows 10 workstation.  

## The workstation as part of the domain – testing services  

On WindowsClient I opened Command Prompt as the domain administrator
and entered the domain administrator credentials. I ran
`gpresult /USER Prod /r`, which showed the Group Policies affecting
the computer settings.  

### Testing network shares  

I logged in to my file server and mapped the network shares Data and
Person manually for the users Prod and Marknon.  

<img width="531" height="243" alt="image" src="https://github.com/user-attachments/assets/70d28bd3-1ea6-4a2e-bb14-cc2c889ed510" />  

*Network shares for the user Prod*  

<img width="357" height="108" alt="image" src="https://github.com/user-attachments/assets/23ec1917-b8e6-4c8b-91bb-aeaae2d6eb13" />  

*Network shares for the user Marknon*  

### Testing the TEST website  

I tested the domain's websites with Internet Explorer:  

- http://intra.harjula.Ian/ → the TEST page opened

<img width="470" height="396" alt="image" src="https://github.com/user-attachments/assets/16d8d5fd-d4c6-400a-ad44-a943e10e0cb3" />  

- http://web.harjula.Ian:5004/ → redirected to Haaga-Helia's website

<img width="402" height="337" alt="image" src="https://github.com/user-attachments/assets/48b876bb-9f88-4a51-853c-0f48d92de3cb" />  

I also tested the FTP connection. I opened File Explorer and entered
ftp://intra.harjula.Ian/ in the address bar. I added a folder and a
text file named WinClient1-Harjula.txt to the FTP share. I then
opened the FTP site in the web browser by entering
ftp://intra.harjula.Ian/ in the address bar.  

<img width="570" height="171" alt="image" src="https://github.com/user-attachments/assets/50815217-0528-4f0a-a8fa-484e8e9d71b4" />  

## What I learned  

In this task I revised creating a virtual machine and configuring its
settings, as well as installing Windows. I also learned to configure
the network manually. I learned to join a computer to the domain and
to make sure it receives the correct Group Policies by moving it to
the correct container. I learned to use tools such as `gpresult` and
`slmgr.vbs`, and to test network shares, HTTP and FTP on a domain
computer.  




 






