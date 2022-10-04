
TAKE SNAPSHOT!!!!!! <3
Firewall:
NETWORK ADAPTERS: 
1 = WAN
2 = LAN

ASSIGN INTERFACES:
Find the MAC addresses of FW1’s network adapters
In FW1: Select 1
Em0 = WAN
Em1 = LAN
Hit <enter> if prompted to add another

SET INTERFACE IP ADDRESS:
Select 2
Select 1 for WAN interface
NO DHCP FOR WAN IPV4 ADDRESS
/24 SUBNET MASK
Upstream gateway = ??????
Gateway as IPV4 name server
NO IPV6, NO to DHCP
<enter> bypasses IPV6 config
HTTP for GUI, NO.

Select 2 for LAN interface
NO DHCP
Enter LAN IP Address
/24 SUBNET MASK
NO UPSTREAM LAN GATEWAY <enter>
NO DHCP
<enter> to bypass IPV6 config
NO ENABLE LAN DHCP SERVER
NO REVERT TO HTTP

WKS01!!!!
Network adapter 1: LAN
Your hostname/computer name should be set to wks01-yourfirstname.
Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.
ADD A LOCAL ADMIN ACCOUNT: 
https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit#heading=h.guaw6r7wcr5j

DONT FORGET NETWORK CONFIGURATIONS (ETHERNET→ ADAPTER SETTINGS→ IPv4)

FIREWALL GUI CONFIG
Navigate to fw01's IP LAN IP address (bypass any certificate warning). Type the IP or some into chrome

The following are screens where you need to change the default.
Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN
⦁	System Wizard: General Information
⦁	Hostname: fw1-yourfirstname
⦁	Domain: yourfirstname.local
⦁	Primary DNS: 8.8.8.8
⦁	System Wizard:  Configure WAN Interface
⦁	RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
⦁	System / User Manager:  Set Root Password
⦁	Up to you. If you set it, then you need to remember it!
____________________________________________________________________________

AD01
Network Adapter: LAN

Use default settings with the following exceptions
⦁	Product Key -> Do this later
⦁	Administrator Password

Host & Network Config:
Launch Server Manager
Change Ethernet Adapter options for IPV4 Properties with new IPS, make sure FIREWALL is running
Time should be set to UTC-5:00 Eastern Time (US & Canada)
Computer name:  ad01-yourname (make sure you get this right). 
REBOOT YO STUFF!!!
Check connectivity on PowerShell: whoami / ping google.com

Installing ADDS Role:
Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services: 
Choose the restart destination server option, and select yes on the confirmation dialog.  
PROMOTION
After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.

IN DEPLOYMENT CONFIG: We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name.
Enter a DSRM password.  This password is used to recover the directory in case of error.  You would use it in production if things went terribly wrong.

When you log back in, you will be logging in as the Domain Administrator (with credentials in Active Directory) as opposed to the Local Administrator (credentials stored locally within Windows OS credentials & not in AD domain credentials).
 
DNS Server in the ethernet thing should update on ad01

Open DNS manager from server manager
Forward Lookup Zone:
Fatima.local: New Host(A or AAAA)
Add an entry for my ad01.fatima and fw01
CHECK Create associated (PTR) record

Reverse Look up zone DNS
New zone
Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5.

Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties.

CREATE NAMED DOMAIN USERS ON AD01:
AD DS -> Active Directory Users and Computers
Under the Domain's user folder, add a new User.
This user (first.lastname-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this.
Uncheck user must change password at next login.
ADD to group (Domain Admins)
Create a non-privileged account (Skip the addition to Domain Admins) for user first.lastname

PREPARING WKS01 TO JOIN YOURNAME.LOCAL
Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier. In ethernet thanggggg
Nslookup fw01-fatima.fatima.local
Ping fw01-fatima.fatima.local
Ping fw01-fatima
Hostname
Ping fatima.local

If I need change hostname: control panel -> system and security -> system -> system properties 
RESTART COMP
____________________________________________________________________________
DHCP
Configure to LAN
Nmtui setup: https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing

Adding privileged user: watch video
Networking test: ping -c1 google.com

NOT DONE!
