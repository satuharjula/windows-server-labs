# Group Policy Modeling  

## Modeling Group Policy  

On WindowsServer_DC I opened Server Manager and Group Policy
Management. I right-clicked Group Policy Modeling and selected the
Group Policy Modeling Wizard. I continued from the start page,
selected my domain controller and clicked Next. In the next window I
selected Container in my Active Directory and entered the LDAP paths
of the target containers. Next, I selected Everyone in the User
Security Groups and Computer Security Groups windows and continued.
I left the WMI Filters for Users and WMI Filters for Computers
selections empty and clicked Next. A summary opened, and I clicked
Next and Finish.  

### Result of the modeling  

In Group Policy Management I selected my modeling result,
right-clicked it and selected Save Report. I saved the report as an
HTML file on the desktop of my virtual machine.  

### How is the report useful for IT administration and the company?  

From the report, an administrator can see where the policies come
from and what settings they contain. For example, incorrect settings
can be found quickly. The report also saves time, because the
settings in it do not have to be checked manually.  

### What is Resultant Set of Policy (RSoP)?  

RSoP means the combination of Group Policies that apply to a specific
user or computer in the domain.  

## An extract of the current Active Directory structure  

On WindowsServer_DC I opened Server Manager and selected Tools >
ADSI Edit. I right-clicked ADSI Edit and selected Connect to, used
the same settings as before and clicked OK. In ADSI Edit I
right-clicked Default naming context and selected New Query. In the
New Query window I gave the query a name and clicked Browse next to
Root of Search. In the Root of Query window I selected the root of my
domain and clicked OK. I entered the query in the Query String field,
selected Subtree search as the Query Scope and clicked OK.  

## What I learned  

In this task I learned how the effects of Group Policies can be
modeled and analyzed. The task strengthened my understanding of how
the Active Directory structure works and how LDAP queries are used.  
