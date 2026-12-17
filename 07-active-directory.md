# Active Directory: users, groups and OUs  

## Exploring the contents of Active Directory  

I started the task by exploring the contents of Active Directory.
I logged in to my domain controller WindowsServer_DC as the
administrator and, following the instructions, opened Active
Directory Administrative Center from the Tools menu in Server
Manager. I opened Tree View, which showed a tree from which I could
open the content view. On the left side of the tree I selected
Builtin to browse its contents. It contained various groups, such as
Administrators, Guests and Users.  

## Creating users and groups  

In Server Manager I opened Active Directory Administrative Center and
selected the Users container. I created a new user in the container
with the following minimum settings: I named it Head Quarter, set the
UPN logon name to Head and set the password according to the
instructions. I also selected Other password options and Password
never expires.  

Next, I created a new group in the Users container by selecting
New > Group. I named the employees' group Non-Management and set the
group type to Security and the group scope to Global. I then added
users to the group: under Members I clicked Add, then Advanced and
Find Now. From the list I selected Headnon Quarter, Prodnon Uction
and Marknon Eting and confirmed with OK, and the group was created in
the Users container.  

In the same way, I created a Management group for the managers and
added the users Head Quarter, Prod Uction and Mark Eting to it.  

### Adding organizational units  

I created two organizational units by clicking my domain name and
selecting New > Organizational Unit. I named them Accounts and
Resources and protected them by selecting Protect from accidental
deletion. As a result, the organizational units were directly in the
root of my domain.  

Next, I created sub-OUs for employees and computers under the main
organizational units. Under Accounts I created three sub-OUs:
HeadQuarters, Production and Management, with the same settings as
before. Under Resources I created the sub-OUs Desktops, Laptops and
Servers.  

<img width="521" height="490" alt="image" src="https://github.com/user-attachments/assets/b2179113-d482-4da1-a6b0-fa89b48adfc0" />  

*The Resources OU and its sub-OUs in Active Directory Administrative Center*  

### Moving users and computers to their own OUs  

I started moving the users and computers I had created earlier from
the Users and Computers containers into their own sub-OUs. I began
with the users Head Quarter and Headnon Quarter: I selected them in
the Users container, clicked Move, and in the Move window selected
Accounts and then the HeadQuarters container. Next, I moved Prod
Uction and Prodnon Uction to the Production container, and Mark Eting
and Marknon Eting to the Management container. My file server
FileServer had been added automatically to the Computers container.  

## LDAP query to the Active Directory database  

On WindowsServer_DC I opened Server Manager and selected Tools >
ADSI Edit. In ADSI Edit I opened the connection settings and accepted
the defaults. I then selected Default naming context and New Query.
In the New Query window I named the query with my student ID and
clicked Browse, selected the Root of Query and clicked OK. I copied
the query text from the instructions into the Query String field,
set the Query Scope and confirmed with OK.  

A screenshot of the result:  

<img width="452" height="181" alt="image" src="https://github.com/user-attachments/assets/645fb001-5f53-4693-9686-eb34f10aaf48" />  

## What I learned  

While writing the report, I noticed that I had named the Management
OU as Marketing. The result of the LDAP query also seemed to have
gone wrong, as the OU part was missing completely, and I started
looking into it as I finished this report.  

In this task I learned to define and manage the contents of Active
Directory: groups, users and organizational units. I also learned to
run a database query to examine the contents of the directory.  

