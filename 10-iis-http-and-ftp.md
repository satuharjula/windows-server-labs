# IIS, HTTP and FTP  

## Installing IIS and FTP  

I started the task by logging in to WindowsServer_FileServer. I
opened Server Manager and selected Manage > Add Roles and Features.
I selected the file server as the installation target and added the
Web Server (IIS) and FTP Server roles, including FTP Service and
HTTP Redirection. Once the selections were made, I clicked Install
and finally Close.  

## Testing IIS and creating my own test page  

I first checked that the IIS server worked by opening
http://localhost/ in the browser. Next, I stopped the Default Web
Site in IIS Manager and copied its folder structure to a new location,
C:\inettesti. I then created a new website named "Testi" and set it
to use this folder. I set the physical path of the site to
C:\inettesti\wwwroot and made sure that it started automatically.  

I edited the iisstart.htm file in a text editor and added the text
"TEST" so that I could clearly see it was my own modified page. When
I started the site and opened it in the browser, the text I had added
was displayed correctly, which showed that the site configuration and
the file path worked as planned.  

## A site on port 5004 and a redirect  

In the next part of the exercise I created a second website that used
the non-standard port 5004. I again copied the contents of the IIS
default site to a new folder, C:\inet5004, and created a new site in
IIS Manager named "5004", set to use that folder and port. I also
edited the site's HTML file and added the word "5004" so that I could
confirm I was on the right page.  

To make the site reachable from other computers in the domain, I
opened the firewall settings and created a new rule allowing TCP
traffic to port 5004. I limited the rule to the domain and private
network profiles and gave it a clear name so it would be easy to
identify later. I then tested the site in the browser and saw that it
worked as intended.  

Finally, I configured a redirect from the 5004 site to an external
address. I used the HTTP Redirect feature in IIS Manager and entered
https://haaga-helia.fi as the redirect address. I chose status code
308 (Permanent Redirect), which sends all requests to this site
directly to Haaga-Helia's website. When I tested the redirect in the
browser, it worked as expected and forwarded me automatically.  

## Configuring and testing FTP  

In the last part I set up the FTP service. I opened IIS Manager and
added a new FTP site named "ftp" with the physical path
C:\inettesti\ftproot. I chose the default port 21 and allowed the
service to start automatically. In the security settings I selected
No SSL for this exercise, but I was aware that using SSL would be
recommended in a real work environment.  

I set authentication to Anonymous and gave both read and write
permissions. I then added a test file to the ftproot folder and
checked in the browser that the file was visible at the FTP address.
The firewall rules did not need any changes here, since port 21 had
been opened automatically when the FTP service was enabled.  

<img width="514" height="180" alt="image" src="https://github.com/user-attachments/assets/68a991ac-cf03-4e21-9eba-669a3fcd9a2d" />  

*All sites in IIS Manager: 5004, Default Web Site, ftp and testi*  

## What I learned  

I learned how to enable the IIS and FTP services in a Windows
environment and how to configure and manage web services with IIS.
I also understood the importance of ports and how the firewall
affects the availability of network services. I learned to open a
specific TCP port and understood how traffic can be limited to the
desired network area.  

Through the redirect features I learned how a website's traffic can
be permanently forwarded to another address, and what HTTP status
code 308 means. In the FTP part I gained experience in sharing files
with a different protocol and understood how FTP differs from, for
example, network shares.  
