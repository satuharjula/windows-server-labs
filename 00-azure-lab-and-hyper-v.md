## Starting point: Azure Lab Services and Remote Desktop  

The lab environment was a virtual machine in Azure Lab Services.
I started the VM from the lab workspace, downloaded the RDP file
and connected over Remote Desktop. On the first connection Windows
warned that the remote computer's certificate could not be verified,
because it was not issued by a trusted certificate authority.
This is expected in a lab environment, so I accepted the certificate
and the connection was established. All of the following exercises
were done inside this Azure VM.  

## Hyper-V virtualization platform  

### Installing Hyper-V and the virtual switch  

After logging in to the Azure VM, I installed Microsoft Hyper-V on it.
The installation restarted the Azure VM, so I had to re-establish
the Remote Desktop connection. Once reconnected, I opened Hyper-V
Manager and created a new virtual switch. I set the switch type
to Internal and named it HyperVVSwitch.  

<img width="552" height="221" alt="image" src="https://github.com/user-attachments/assets/91e985c3-1eb9-4f7d-8a40-47cc84526d5e" />  

### Configuring the virtual network adapter  

I opened PowerShell and ran `Get-NetAdapter` to list the network adapters.
The new virtual adapter, vEthernet (HyperVVSwitch), appeared alongside
the VM's own Ethernet adapter.  

<img width="607" height="273" alt="image" src="https://github.com/user-attachments/assets/9efd8bf2-289e-4a1e-b984-a3d695aa1f95" />  

Next, I assigned an IPv4 address to the virtual adapter. I opened
Network and Sharing Center, selected vEthernet (HyperVVSwitch) and
clicked Properties.  

<img width="226" height="295" alt="image" src="https://github.com/user-attachments/assets/64126cf2-fcb2-4234-a845-38b67ba2648a" />  

From the adapter properties I selected Internet Protocol Version 4
(TCP/IPv4), opened its Properties and entered the given IPv4 settings.  

### Configuring NAT for the virtual network  

To give the virtual machines access to the external network, I configured
network address translation (NAT) in PowerShell:  

<img width="569" height="266" alt="image" src="https://github.com/user-attachments/assets/674e7469-bc3f-4124-871d-669f0ee36550" />  

## What I learned  

The first steps taught me how to connect to a cloud-based lab environment
over Remote Desktop and why certificate warnings appear in lab setups.
I learned to install Hyper-V, create an internal virtual switch, assign
an IP address to a virtual network adapter and configure NAT for the
virtual network. I also became more comfortable using PowerShell.  
