# File server and shares  

## Creating the file server VM  

I opened Hyper-V Manager on my Azure VM and started creating a new
virtual machine. I named it WindowsServer_FileServer, set the memory
to 3072 MB and enabled Dynamic Memory. In Configure Networking I
selected HyperVVSwitch as the network adapter. In Connect Virtual
Hard Disk I selected the location of the virtual hard disk and
continued. A summary of my choices opened, and I clicked Finish.  

After that, I opened the settings of WindowsServer_FileServer in
Hyper-V Manager and increased the number of processor cores to four
on the Processor tab.  

## Configuring the file server  

I started WindowsServer_FileServer from Hyper-V Manager. The VM asked
for country and keyboard settings, which I set. I accepted the license
terms and set the local administrator password, then logged in as the
local administrator.  

Next, I changed the server's IP settings from DHCP to static. In
Server Manager, under Local Server, I opened Ethernet Properties,
selected Internet Protocol Version 4 (TCP/IPv4) and entered the IP
address, subnet mask, default gateway and DNS server given in the
instructions.  

I checked in Local Server that the network was private and tested
the connection with `nslookup kms.core.windows.net`. The command did
not work at first, but I quickly noticed that WindowsServer_DC was
not running. After starting it, I ran the command again and the
address was returned. I then checked in Local Server that the
settings were correct.  

I changed the computer name to FileServer-Harjula. Windows warned
about the NetBIOS name length limit, and I accepted it. I restarted
the server, logged in as the local administrator and checked that the
name was correct. I then opened `gpedit.msc` and enabled the setting
Do not display the lock screen.  

Next, I opened Command Prompt and ran `slmgr /skms 20.118.99.224`.  

<img width="580" height="384" alt="image" src="https://github.com/user-attachments/assets/46875052-aabb-4293-b5a3-c0d899e4266e" />  

I then ran the activation request `slmgr /ato` and received a
notification that the activation was successful.  

## Joining the file server to the domain  

Next, I joined the file server to my Windows domain. First I checked
that WindowsServer_DC was running and logged in to
WindowsServer_FileServer as the local administrator. In Local Server
I clicked WORKGROUP, which opened System Properties, and clicked
Change on the Computer Name tab. I selected Domain and entered
Harjula.Ian. Windows warned about the NetBIOS name length limit,
which I accepted. A Windows Security window then asked for a
username and password, and I entered the domain administrator
account HARJULA\Administrator and its password. Windows confirmed
that joining the domain was successful.  

After that, WindowsServer_FileServer had to be restarted. I then
tested that I could log in to the file server as the administrator,
and it worked.  

## Installing the file server role from the domain controller  

I started by checking that both WindowsServer_DC and
WindowsServer_FileServer were running. I logged in to
WindowsServer_DC, opened Server Manager and selected Manage > Add
Servers. In the window that opened I selected Active Directory,
searched for FILESERVER and added the file server to the domain
controller's server list.  

Next, I installed the file server role on WindowsServer_FileServer
remotely from WindowsServer_DC. In Server Manager on WindowsServer_DC
I opened All Servers, selected my file server and chose Manage > Add
Roles and Features. I selected Role-based or feature-based
installation and chose my file server. I installed the roles File
Server and File Server Resource Manager, selected Restart the
destination server automatically if required and clicked Install.
When the installation was complete, I selected the file server in
All Servers on WindowsServer_DC and clicked Restart Server.  

## Adding network shares to the file server  

I logged in to WindowsServer_FileServer with the administrator
account. In Server Manager I opened File and Storage Services >
Shares and started the New Share Wizard. I selected SMB Share – Quick.
I created a new folder named Files under C:\, so the path became
C:\Files, and selected it. I named the share Data, selected Allow
caching of share and accepted the default permissions. After the
summary I clicked Create.  

On WindowsServer_DC I opened Server Manager > All Servers, selected
my file server and opened Computer Management. An Event Viewer error
appeared, and I clicked OK. I then logged in to the file server with
the administrator account, opened Inbound Rules in the firewall and
enabled the rules given in the instructions. After that I logged out
of the file server.  

Back on WindowsServer_DC, I continued in Computer Management to
System Tools > Shared Folders > Shares and created a new share with
New Share. I set the local folder path to C:\Management and named the
share Person. Under offline settings I selected No files or programs
from the shared folder are available offline. I set the share
permissions according to the principle of least privilege by
selecting Administrators have full access; other users have no
access, and clicked Finish. After that, the Computer Management
Shares view looked like this:  

<img width="549" height="266" alt="image" src="https://github.com/user-attachments/assets/881a6eff-5cc3-46af-ad59-73601ddd6e4e" />  

Finally, I checked the result by logging in to
WindowsServer_FileServer as the administrator. I opened Server
Manager > File and Storage Services > Shares, and it looked like this:  

<img width="632" height="336" alt="image" src="https://github.com/user-attachments/assets/c4ff1533-4d26-4aa5-b721-99e18350b563" />  

## What I learned  

In this task I revised creating a virtual machine and the settings
it needs. I learned to name the computer, assign it an IP address and
check that the network connection works. Especially while configuring
the file server, I learned to use Command Prompt more and more. For
me, the task highlighted that you have to be very careful when
assigning IP addresses.  

While installing the file server role, I learned to install a server
role on a virtual machine and configure its settings remotely. I also
learned to create network shares on my file server both locally and
remotely.  






