# DNS  

## DNS forwarders  

I started the task by configuring a new DNS forwarder in the DNS
service of my domain controller.  

I logged in to my domain controller WindowsServer_DC as the
administrator. I opened Server Manager and selected DNS from the
Tools menu. In DNS Manager I right-clicked my server CONTROLLER-HARJ
and opened Properties. On the Forwarders tab a DNS name server was
listed, and I clicked Edit. I added Google's DNS name server as a new
forwarder by entering the IP address 8.8.8.8.  

## DNS caches  

Next, I examined the role of DNS caches in network use and what DNS
information computers in different DNS roles store.  

### Test 1: Client cache (file server)  

I logged in to my file server WindowsServer_FileServer as the
administrator. I opened Command Prompt and ran
`nslookup wikipedia.org`. I then visited the same address with the
web browser on my domain controller.  

I left the domain controller running in the background and switched
to the file server. I opened PowerShell and ran the command shown in
the image below.  

<img width="571" height="109" alt="image" src="https://github.com/user-attachments/assets/0e53b80d-e072-4066-a445-525c2907cc4a" />  

### Test 2: Client cache on the DNS server (domain controller)  

On my domain controller I opened Command Prompt and ran
`nslookup campusonline.fi`. I then opened campusonline.fi in the web
browser. After that I ran `ipconfig /displaydns` in Command Prompt to
view the DNS client cache.  

### Test 3: DNS server cache  

On my domain controller I opened DNS Manager and selected Advanced
from the View menu to show the DNS server cache. Cached Lookups
appeared in the DNS Manager tree view, and under it I opened the fi
top-level zone. The result of my name query for campusonline.fi was
stored in my DNS server's cache under the fi zone. Wikipedia.org was
stored in the same way under the org zone. Under the org zone there
were two records: an A record containing the IPv4 address of
wikipedia.org and an AAAA record containing its IPv6 address. I
opened the properties of the A record to examine it.  

Next, I tried clearing the DNS client cache by running
`ipconfig /flushdns` on my domain controller. I also tried clearing
the DNS server cache by running `Clear-DnsServerCache` in PowerShell.  

## Adding records and a reverse lookup zone  

### CNAME records  

On my domain controller I opened DNS Manager and Forward Lookup Zones,
then right-clicked the zone and selected New Alias (CNAME). In the
New Resource Record window I set the Alias name to intra. I browsed
the tree until I found FileServer-Harjula (Host A) and set it in the
FQDN field. I then repeated the same steps, changing only the Alias
name to web, after which it looked like this:  

<img width="543" height="239" alt="image" src="https://github.com/user-attachments/assets/a274bc5e-19e7-40ca-8145-005d26500b66" />  

### Reverse lookup zone  

On my domain controller I opened DNS Manager, right-clicked Reverse
Lookup Zones and selected New Zone. The New Zone Wizard opened, and I
followed the instructions in the task. In the Network ID field I
entered my Hyper-V network, 10.208.0. I then continued and selected
Allow only secure dynamic updates. The result is shown in the image
below:  

<img width="429" height="216" alt="image" src="https://github.com/user-attachments/assets/d62bfa90-c392-4585-9b43-6f008ce9207c" />  

### PTR records  

On my domain controller I opened DNS Manager and selected the zone
0.208.10.in-addr.arpa that I had created earlier. I right-clicked it
and selected New Pointer (PTR). In the Host name field I clicked
Browse and selected the name record of my domain controller, then
entered the host part of the domain controller's IP address in the
Host IP Address field. I repeated the same steps for my file server,
selecting its name record and entering its host part.  

### Testing my domain's zones and records  

On my file server I opened Command Prompt and ran the following
commands:  

<img width="441" height="105" alt="image" src="https://github.com/user-attachments/assets/5dd72c86-ec43-47bb-9fe9-41a33653a28d" />  

<img width="445" height="123" alt="image" src="https://github.com/user-attachments/assets/4a3bbe62-77bb-46e8-a73b-5b10ca4701ab" />  

At this point I also noticed that I had named the domain incorrectly
at the beginning of the course. It should have been harjula.lan, not
harjula.ian.  

**Which zone and records did these commands test?**  
The harjula.lan zone and the Alias (CNAME) records intra and web.  

On my file server I then ran the following commands in Command Prompt:  

<img width="402" height="107" alt="image" src="https://github.com/user-attachments/assets/bf05e4d9-471d-4ede-bea7-f77e13be23ad" />  

<img width="382" height="101" alt="image" src="https://github.com/user-attachments/assets/8fda5f14-c7b0-4c9a-9560-8278522146c6" />  

**Which zone and records did these commands test?**  
The zone 0.208.10.in-addr.arpa and the PTR records 10.208.0.10 and
10.208.0.12.  

## Custom zones  

Applying the instructions from task 3, I created a new reverse lookup
zone for the network 10.120.41.  

### Forward lookup zone  

On my domain controller I opened DNS Manager, right-clicked Forward
Lookup Zones and selected New Zone. In the New Zone Wizard I used the
same options as before. I set the zone name to HARSAT.COM and
continued.  

### A and PTR records  

On my domain controller I opened DNS Manager and my forward lookup
zone HARSAT.COM. I right-clicked it, selected New Host (A or AAAA)
and created three new host (A) records: HOST-1, HOST-2 and HOST-3,
with the IP addresses 10.120.41.10, 10.120.41.20 and 10.120.41.30.
After that, the result looked like this:  

A records:  

<img width="573" height="232" alt="image" src="https://github.com/user-attachments/assets/9624efa2-90ce-4384-8c9b-42e7c6b8fbef" />  

PTR records:  

<img width="524" height="221" alt="image" src="https://github.com/user-attachments/assets/d85df3b6-693b-4542-af3c-182270106881" />  

### Test 1  

I kept my domain controller running and started my file server. On
the file server I ran the following **forward** lookup queries in
Command Prompt:  

<img width="428" height="104" alt="image" src="https://github.com/user-attachments/assets/58c7cd66-5b43-4c8c-a643-3bcc22816338" />  


<img width="421" height="111" alt="image" src="https://github.com/user-attachments/assets/914a06fc-4aac-49cf-8fac-7e97f68a0bea" />  


<img width="427" height="106" alt="image" src="https://github.com/user-attachments/assets/3288ef98-0aa8-45b4-97a2-23f03547b9d1" />  


### Test 2  

On my file server I ran the following **reverse lookup** queries:  

<img width="390" height="108" alt="image" src="https://github.com/user-attachments/assets/d766cdd4-9590-4732-997f-cf56898062ce" />  


<img width="414" height="111" alt="image" src="https://github.com/user-attachments/assets/8bf0a653-6be5-4429-a0ce-927c64977b34" />  


<img width="396" height="114" alt="image" src="https://github.com/user-attachments/assets/ac570409-661b-4fad-8747-58d0648d38a1" />  


## What I learned  

I learned to understand the importance of DNS in a Windows domain and
its role in name resolution. I learned how forward and reverse lookup
zones work and what kinds of records they contain, such as A, CNAME
and PTR records, and I also learned to create these zones and records.
I understood the importance of DNS caches on both the client and the
server, and how they speed up name queries. I learned how DNS
forwarders work and how they direct queries to external name servers.  

In this exercise I also learned to use several commands in Command
Prompt and PowerShell, such as `nslookup`, `ipconfig /displaydns`,
`ipconfig /flushdns`, `Get-DnsClientCache`, `Show-DnsServerCache` and
`Clear-DnsServerCache`. With these I was able to examine and manage
DNS records and caches effectively.  



















