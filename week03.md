# Week 3 Journal entry

Will be added soon

![Week03 arp screenshot](./images/screenshot-arp-table.PNG)
![Week03 reachable screenshot](./images/reachable-screenshot.PNG)
![Week03 permanent screenshot](./images/permanent.PNG)
# MAC addresses of two device which is reachable
-  28-52-61-4D-35-55
-  01-00-5E-7F-FF-FA

This MAC address belongs to the computer which are in the same LAN. This is because ARP is used to get the MAC address of the IP within the same LAN

![network diagram ](./images/week3-task3-switch_4_pc.png)

![network diagram ](./images/week3-task3-switch_8_pc.png)

**Task4 Analyse Ping Packet Capture**

![Wireshark display](./images/week3-task4-wireshark.PNG)

![Wireshark display](./images/week3-task4-networkdiagram.png)

The Purpose of ARP is to broadcast the IP address to all the devices inside a network to request for the particular IP addresses MAC address.

The Host device connected to a network wanting to communicate with some other device sends a ARP request messsage. Host device use ARP to get the MAC address of the other device.

![network diagram](./images/week3-task4-arppacket.png)

The ICMP packet is composed of Ethernet, IPV4 and ICMP Echo message. The first ICMP message has 14 bytes Ethernet, 20 bytes IPV4 and 40 bytes ICMP echo message which makes 74 bytes in total.

![network diagram](./images/week3-task4-icmppacket.png)

## Reflection

The lesson provided help me understand the concept of data flow in a network, usage of tools such as wireshark and draw.io, the packet structure and the ARP purpose
