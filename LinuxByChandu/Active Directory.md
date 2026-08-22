Active Directory : - 
We have two network models : - 
## Workgroup Model 
## Domain Group

# Workgroup 
 No Centralized data base, This model uses SAM (Securitay Account  Manager) data base it is local database avaible all the local machine.
 By Using this model We can't manage autentication/autherization centrally, It is suit for home network or small network
 If we have 10 workstation and 10users - we have to create 10 users and set password in each and every workstation.

 # Domain Group
 Using Centralized data base and we can manage Mutliple users authentication, authorixation, policies
 It is a server & client - Server having server os , windows 2003 2008 2022, 2016 2019 -- - Once we installed Active directory service then we can call it
 Domain controller. 
 It uses databse called NTDS.DIT - new technlogy Directory services.Directory Information Tree

 What is an active directory what is the use and what it will do , how to works 



 Active Directory Domain Services (AD DS) Installation

Prerequisite:
Install Windows Server Operating System.

Step 1:
Open Server Manager
      ↓
Manage
      ↓
Add Roles and Features
      ↓
Role-based or feature-based installation
      ↓
Select the server
      ↓
Server Roles
      ↓
Select Active Directory Domain Services (AD DS)
      ↓
Click Add Features
      ↓
Install

Note:
At this stage, only the AD DS role is installed. The server is NOT yet a Domain Controller.

Step 2:
Click "Promote this server to a domain controller"

Choose one of the following:

• Add a new forest (First Domain Controller)
• Add a domain controller to an existing domain
• Add a new domain to an existing forest

For a new environment, select:

Add a new forest

Root Domain Name:
Example:
company.local
company.com
lab.local

(Note: The root domain name must be a fully qualified domain name (FQDN).)

Click Next.

Configure Domain Controller Options:

✔ Domain Functional Level
✔ Forest Functional Level
✔ DNS Server
✔ Global Catalog (GC)
✔ Set DSRM (Directory Services Restore Mode) Password

Click Next.

NetBIOS Domain Name:
Windows automatically generates it from the domain name.

Example:

Root Domain Name:
company.local

NetBIOS Name:
COMPANY

(The NetBIOS name does not have an extension such as .local or .com.)

Click Next until Prerequisites Check passes.
Click Install.

The server automatically restarts.

After reboot:

Windows Server
      ↓
Install AD DS Role
      ↓
Promote Server to Domain Controller
      ↓
Configure Domain Name
      ↓
Set DSRM Password
      ↓
Restart
      ↓
Domain Controller Ready
===========================================