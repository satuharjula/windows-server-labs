# Building and Administering a Windows Server Environment  

Lab work from the Windows Servers course at Haaga-Helia University of Applied Sciences.  

## Environment  

| Machine | Role | Services |  
|---|---|---|  
| WindowsServer_DC | Domain Controller | AD DS, DNS, Group Policy |  
| WindowsServer_FileServer | Member server | File services (SMB), IIS, FTP |  
| WindowsClient | Workstation (Windows 10) | Domain member |  

- Virtualization: Hyper-V on an Azure Lab Services VM, internal virtual switch and NAT to the external network  
- Network: 10.208.0.0/24, static IP address  
- Domain: a new AD forest and domain  

## What I did  

**Virtualization and networking**  
- Installed Hyper-V, created an internal virtual switch and configured NAT with PowerShell  
- Built a Windows Server template VM, generalized it with Sysprep and cloned the servers from it  
- Configured static IP addresses, default gateways and DNS settings, and tested connectivity (`ping`, `nslookups`)  
- Activated Windows usind KMS (`slmgr`)

**Active Directory**  
- Installed the AD DS role and promoted the server to a domain controller in a new forest  
- Joined the file server and the workstation to the domain  
- Created users, security groups (Management, Non-Management) and an organizational unit structure (Accounts / Resources with sub-OUs)
- Moved users and computers into the correct OUs and ran LDAP queries with ADSI Edit  


**DNS**  
  - Added a forwarder to an external name server  
  - Inspected and cleared client and server DNS caches (`ipconfig /displaydns`, `/flushdns`, `Clear-DnsServerCache`)  
  - Created forward and reverse lookup zones with A, CNAME and PTR records  

**File services and permissions**  
- Installed the File Server role remotely from the domain controller using Server Manager  
- Created SMB shares and set NTFS and share permissions following the principle of least privilege  
- Enabled the required firewall rules  

**Group Policy**  
- Created Group Policy Objects, linked them to OUs and adjusted link order  
- Configured settings such as password complexity, logon behaviour and Kerberos policy  
- Modelled policy results with Group Policy Modeling (RSoP) and verified them on the workstation (`gpresult`)  

**Web and FTP services**  
- Installed IIS and set up two websites, one of them on port 5004  
- Created a firewall rule limiting that port to domain and private networks  
- Configured an HTTP 308 redirect and an FTP site

**Workstation**  
- Installed a Windows 10 workstation, joined it to the domain and moved it to the correct OU  
- Tested network shares, Group Policy, HTTP and FTP from the workstation  

## Reports  

- [Azure Lab and Hyper-V](00-azure-lab-and-hyper-v.md)
- [DHCP and networking concepts](02-dhcp-and-networking-concepts.md)
- [Server template and Sysprep](03-server-template-and-sysprep.md)
- [Domain Controller](04-domain-controller.md)
- [File server and shares](05-file-server-and-shares.md)
- [DNS](06-dns.md)
- [Active Directory](07-active-directory.md)
- [Share permissions and Group Policy](08-share-permissions-and-group-policy.md)
- [Group Policy Modeling](09-group-policy-modeling.md)
- [IIS, HTTP and FTP](10-iis-http-and-ftp.md)
- [Joining a workstation to the domain](11-workstation-domain-join.md)

## Tools  

Hyper-V Manager, Server Manager, Active Directory Administrative Center, ADSI Edit, DNS Manager, Group Policy Management, IIS Manager, Computer Management, Windows Defender Firewall, PowerShell and the command line (`nslookup`, `ipconfig`, `ping`, `slmgr`, `gpresult`, `sysprep`).  

## What I learned
 
This course was my first experience building a server environment from scratch. I learned how domain services depend on each other: if the domain controller is down, DNS stops working and so does everything else. I also learned to be precise with IP addresses and names, since a single typo in the domain name follows you through the whole project. Most importantly, I learned to test every change right away and to troubleshoot systematically when something doesn't work.  
