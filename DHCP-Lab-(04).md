In this lab, I downloaded puTTY to access my CentOS server. We configured the DHCP services and started off by doing 'sudo -i' to get to root. To open the file I typed, 'vi /etc/dhcp//dhcpd.conf' and it pulled up a text box that I was able to edit and I added things like the image below.

![](https://i.gyazo.com/cff80f3181423c007c65d4fc1540323f.png)

Lets not forget to restart it.. 'systemctl start dhcpd' / status / enable

You will also need to configre the firewall to allow incoming DHCP requests by: 'firewall-cmd --list-all''firewall-cmd --add-service=dhcp --permanent' 'firewall-cmd --reload' and then list all again to see, which adds ports associated with dhcp permanently. 



Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.

TCP - Transmission control protocol, it configures things such as the subnet mask information, default gateway IP addresses and domain name system (DNS) addresses. By filtering TCP packets, you can sometimes see the three way handshake
* https://www.youtube.com/watch?v=3Zb_EebU22o

DNS - Domain name system: Translates domain names into IP addresses and then DHCP assigns the IPs to devices when they connect to a network.
* https://www.youtube.com/watch?v=qYh6k-S5xC4

TTL - Time to live: "If your DHCP server is 10 or more hops away, the TTL will expire in transit and the DHCP discovery packets gets dropped." 

SOURCE: https://kb.vmware.com/s/article/71328#:~:text=Distributed%20logical%20router%20sets%20an,DHCP%20discovery%20packets%20gets%20dropped.