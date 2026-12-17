# Share permissions and Group Policy  

## Network share permissions  

I started the task by opening WindowsServer_DC and selecting All
Servers in Server Manager. I selected my file server from the list
and opened Computer Management. In Computer Management I went to
System Tools > Shared Folders > Shares, selected Person and opened
its Properties.  

### Folder permissions  

In the Properties window I opened the Security tab and clicked
Advanced. In the view that opened I clicked Disable Inheritance,
which opened a pop-up window, and I kept the group's existing
permissions. I then removed the Users groups from the permissions of
the Person share.  

Next, I started adding permissions to the Person share for the
Management group. I clicked Add and then Select a principal, followed
by Advanced and Find Now. From the list of users and groups I
selected Management and clicked OK. I then set the Management group's
permissions to the Person share: under Applies to I selected This
folder only, then Show advanced permissions. I selected List folder /
read data and Create folders / append data and confirmed with OK. Now
the Users groups were removed, and the Management group had Special
permissions to This folder only.  

### Share permissions  

In the Person Properties window I selected Share Permissions and
clicked Add. I continued with Advanced and Find Now and selected the
Management group from the list. I clicked OK twice and returned to
the Person Properties window. I gave the group Read permission and
closed the window with OK.  

## Adding Group Policy  

On WindowsServer_DC I opened Server Manager and selected Tools >
Group Policy Management. In the window that opened I right-clicked
Group Policy Objects, selected New and created the Group Policy
Objects given in the instructions.  

### Linking the Group Policy Objects  

In Group Policy Management I right-clicked Resources and selected
Link an Existing GPO. I selected ResourcesGP and clicked OK. The link
was now ready, and I repeated the linking for the others as well.  

### Group Policy inheritance and order in an OU  

In Group Policy Management I selected Desktops and then Group Policy
Objects. I changed the link order by selecting LogonPolicyGP and
clicking the up arrow.  

## Group Policy settings  

### Default Domain Policy  

I enabled the following setting: Default Domain Policy > User
Configuration > Preferences > Control Panel Settings > Internet
Settings, where I right-clicked and selected New > Internet
Explorer 10. In the New Internet Explorer 10 Properties window I
opened Security, cleared Enable Protected Mode and clicked OK.  

Next, I enabled: Default Domain Policy > Computer Configuration >
Policies > Windows Settings > Security Settings > Account Policies >
Password Policy > Password must meet complexity requirements
(Enabled).  

I then enabled: Default Domain Policy > Computer Configuration >
Policies > Windows Settings > Security Settings > Local Policies >
Security Options > Interactive logon: Do not require CTRL+ALT+DEL
(Enabled). After that, I closed the Group Policy Management Editor.  

### LogonPolicyGP  

I enabled the following settings: LogonPolicyGP > Computer
Configuration > Policies > Administrative Templates > System >
Logon > Always wait for the network at computer startup and logon
(Enabled) and Do not display network selection UI (Enabled).  

### DesktopsGP  

I enabled the following setting: DesktopsGP > Computer Configuration
> Policies > Windows Settings > Security Settings > Local Policies >
Security Options > Interactive logon: Don't display last signed-in
(Enabled).  

I also enabled: DesktopsGP > Computer Configuration > Policies >
Windows Settings > Security Settings > Account Policies > Kerberos
Policy > Enforce user logon restrictions (Enabled) and Maximum
lifetime for user ticket renewal (3 days).  

### ResourcesGP  

I opened the following setting: ResourcesGP > Computer Configuration
> Policies > Administrative Templates > Network > Link-Layer Topology
Discovery. I enabled Turn on Mapper I/O (LLTDIO) driver and Turn on
Responder (RSPNDR) driver, and for both I selected Allow operation
while in domain.  
 
## What I learned  

I learned to manage network share permissions, and to create and
manage Group Policies and link them to the correct organizational
units. I also learned to define the contents of Group Policies.  
