# Server template and Sysprep  

## Creating the template VM in Hyper-V  

I created a new virtual machine in Hyper-V Manager using the
New Virtual Machine Wizard and named it WindowsServerTemplate.
I chose these settings:  

- Generation: Generation 1  
- Memory: 3072 MB with Dynamic Memory enabled  
- Network: HyperVVSwitch  
- Virtual hard disk: WindowsServerTemplate.vhdx, 30 GB  
- Installation: operating system from a bootable CD/DVD image

 <img width="499" height="379" alt="image" src="https://github.com/user-attachments/assets/4ba329ff-5717-4293-9561-5d87f8bb8655" />  
 
*Creating the virtual hard disk for the template VM*  

After creating the VM, I opened its settings and increased
the number of virtual processors to four.  

 <img width="447" height="426" alt="image" src="https://github.com/user-attachments/assets/5ae7ec66-a8eb-41c1-953f-74335df0cb04" />  

*VM settings: 3072 MB memory, 4 virtual processors and HyperVVSwitch*  

## Installing Windows Server  

I connected to the VM and started it. In Windows Setup I selected
Finnish time and keyboard settings, accepted the license terms and
chose Custom: Install Windows only (advanced). The installation took
about ten minutes, after which the VM restarted. I ejected the
installation media, set the administrator password and logged in
as the administrator.  

<img width="474" height="380" alt="image" src="https://github.com/user-attachments/assets/47206855-5fb9-420e-983d-962dc2f24de2" />  

*Windows Server installation running in the virtual machine*  

## Generalizing the template with Sysprep  

To use the VM as a template for future servers, I generalized it
with Sysprep. I opened Command Prompt as administrator and ran:  

`C:\Windows\System32\Sysprep\sysprep.exe /generalize /shutdown`  

<img width="620" height="256" alt="image" src="https://github.com/user-attachments/assets/ed66f39d-346d-4c49-806d-051144681eb2" />  

After Sysprep finished, the VM shut down and restarted. The language
settings and password did not need to be configured again, since
they were the same.  

## Cloning the template  

I shut down WindowsServerTemplate, opened Hyper-V Manager and
exported the VM to the path given in the instructions.  

<img width="493" height="330" alt="image" src="https://github.com/user-attachments/assets/f36df298-43e1-4172-9df8-16165fc8639e" />  

I then opened the export folder, copied the virtual hard disk file
into two files and named them according to the instructions.  

<img width="651" height="239" alt="image" src="https://github.com/user-attachments/assets/a195ebac-5d10-4872-8be6-693b0e64df1e" />  

These tasks improved my skills in managing virtual machines in
Hyper-V. Installing Windows and preparing a server were completely
new to me, since I had not done either before. The tasks went
smoothly overall and were enjoyable to do. Copying the virtual disk
into two files in the correct directory path was difficult at first,
but I got help and learned how to do it.  






 

