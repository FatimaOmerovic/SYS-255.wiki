In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article.


Being logging in. First check to see if there is one assigned by using the command ifconfig. Type 'nmtui' in. Hit edit connection and change the ipv4 from automatic to manual. Add the address and netmask in the same line and then gateway and dns servers. You can also set the hostname from 'nmtui'. Make sure you 'restart network' and then try the ifconfig. If hostname hasnt updated just log out. 

