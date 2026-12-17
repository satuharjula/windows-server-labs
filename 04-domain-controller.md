# Domain Controller  

## Creating the domain controller VM  

I started by creating a new virtual machine based on the Windows
template I made in the previous task and its virtual hard disk file.
I named the new VM WindowsServer_DC, set the memory to 3072 MB and
enabled Dynamic Memory. I selected HyperVVSwitch as the network
adapter. In the Virtual Hard Disk step I chose Use an existing
virtual hard disk and browsed to the location of the disk file.  

Next, I opened the settings of WindowsServer_DC in Hyper-V Manager
and increased the number of processor cores to four on the
Processor tab.  

## Configuring the domain controller  

I started WindowsServer_DC and completed the initial Windows setup.
In Server Manager, under Local Server, I opened Ethernet Properties
and entered the subnet mask, default gateway and DNS servers in the
IPv4 settings.  

Next, I set the network to private. I opened Command Prompt as
administrator and ran `gpedit.msc`, then navigated to Local Computer
Policy > Computer Configuration > Windows Settings > Security
Settings > Network List Manager Policies > Network and set the
Network Location to private.  

I tested the IP settings by running `nslookup haaga-helia.fi`, which
returned the correct IP address 94.237.113.214. I also checked in
Local Server that the settings matched the instructions: Private: On
and Ethernet: 10.208.0.10, IPv4 enabled.  

I then changed the computer name to Controller-Harjula and restarted
the VM. After logging back in, Local Server showed the updated name.  

Next, I activated Windows. I checked the current activation status
with `slmgr.vbs /dlv` and set the KMS server with
`slmgr /skms kms.core.windows.net`.  

<img width="548" height="355" alt="image" src="https://github.com/user-attachments/assets/bcd05f97-86d8-4d79-b4de-3e803c598711" />  

Finally, I ran `slmgr /ato` to activate Windows, and the activation succeeded.  

## Installing AD DS and promoting the server to a domain controller  

In Server Manager on WindowsServer_DC, I opened Add Roles and Features
and chose Role-based or feature-based installation. I selected my
server from the list and chose the AD DS role, keeping the default
features. On the confirmation page I selected Restart the destination
server automatically if required and clicked Install.  

After the AD DS installation, I promoted WindowsServer_DC to a domain
controller. In Server Manager I opened the AD DS notification and
chose Promote this server to a domain controller. I selected Add a
new forest and named the domain Harjula.Ian. In the domain controller
options I selected Domain Name System (DNS) Server and set the
password. The NetBIOS domain name was filled in automatically from
the first part of the domain name, and I kept the default paths.
After the prerequisites check I clicked Install. The installation
succeeded, the server restarted, and it was now a domain controller.  

Finally, I tested logging in as a domain user. The login screen
showed HARJULA\Administrator, and I logged in with it. Server Manager
opened and showed the services I had installed and their status.  

<img width="598" height="433" alt="image" src="https://github.com/user-attachments/assets/c8019c92-1e4f-4445-afb4-bbd979fdccbb" />  

*Server Manager showing the AD DS and DNS roles running*  

## What I learned  

In these tasks I revised how to create a virtual machine, including
its memory settings and adding processor cores. I learned network and
system settings such as IP configuration, changing the computer name,
setting the network to private and activating Windows. I learned to
install server software and add the AD DS role to it, and to create
a domain and configure it with AD DS. I also learned to test network
connections and to verify their settings in Server Manager and on
the command line.  

## Applying the skills at work  

I can apply the skills I learned in these tasks in many ways at work.
I can create and manage Windows Server environments, configure IP
settings, and set up and test network connections. In addition,
configuring and managing AD DS are key skills needed in maintaining
and managing infrastructure.  



