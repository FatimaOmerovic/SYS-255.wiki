- In this lab we used vSphere. The goal of the lab is to configure a firewall that separates my LAN from others in the class. I had to also configure a single Windows 10 Workstation to communicate with the internet, and was successful. I used a program I haven't used which was Windows Powershell. Some of the commands used in the CMD prompt, worked in Powershell such as 'ipconfig' and 'hostname'.

fw01/firewall: 
- logging into pfsense to adjust firewall. Inputting hostname, domain, and primary DNS. Unchecking "Block private networks from entering via WAN" for RFC1918 networks. 

Terms:
- Snapshot: The state of a system at the time it's captured.
- WAN: Wide Area Network
- LAN: Local Area Network
