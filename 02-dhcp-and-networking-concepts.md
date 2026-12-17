# DHCP and networking concepts  

Before building the server environment, I studied the key networking
concepts the domain relies on.  

## DHCP  

DHCP (Dynamic Host Configuration Protocol) automatically assigns IP
addresses to devices on a network. When a device joins the network,
it broadcasts a DHCP request, and the DHCP server offers it an IP
address. Once the device accepts the address, it can start
communicating on the network. In addition to the IP address, DHCP can
provide the subnet mask, default gateway and DNS server.  

## DNS  

DNS (Domain Name System) is the name service of the internet. It
translates domain names, such as haaga-helia.fi, into IP addresses.  

## Helper address  

A helper address (IP helper) is a router setting that forwards DHCP
requests to a DHCP server in another network. DHCP requests are
broadcasts, which routers do not forward by default, so the helper
address relays them onward as unicast messages.  
