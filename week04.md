# Week 4 Journal entry
## View Routing Table

![Week04 routing screenshot](./images/week04.PNG)


- To get information about network adaptor, I have used the command Get-NetAdapter and from the information displayed, I selected the InterfaceIndex 8 as it is up. Many tools use the
“all 0’s” address as a special case.
*  for local boardcast (send to all device in the same network) it use direct.
*  Send to 224.0.0.0/4 (special multicast address starting 224) to send direct.
*  To send to all devices or anyone  on the network 10.142.32.0 its directed boardcast.
*  Send direct to the device at address 10.142.32.90, 
*  Use 10.142.32.1 to send to anyone else in the Internet.
As per the routing table all the networks are direct except the IP in the line number 6 which has the Next Router 10.142.32.1

**Task 4 IP Network Design**
### a
|Name of Devices| IP address |
|---------------|------------|
|     PC 1      | 67.39.10.6 |
|     PC 2      | 67.39.10.5 |
|     PC 3      | 67.39.10.7 |
|     PC 4      | 80.93.11.5 |
|     PC 5      | 80.93.11.8 |
|   Switch A    | 67.39.10.0 |
|   Switch B    | 80.93.11.0 |
|     Ra        | 67.39.10.1 |
|     Rb        | 80.93.11.1 |

### b
![Week04 routing screenshot](./images/week4-task4.png)

![Week04 routing diagram](./images/week4-task4-group-work.drawio)

### c

**Routing table for PC 1**

|Destination|  Next  |
|-----------|--------|
| Network A | Direct |
|     *     |   Ra   |

**Routing table for PC 2**

|Destination|  Next  |
|-----------|--------|
| Network A | Direct |
|     *     |   Ra   |

**Routing table for PC 3**

|Destination|  Next  |
|-----------|--------|
| Network A | Direct |
|     *     |   Ra   |

**Routing table for Ra**

|Destination|  Next  |
|-----------|--------|
| Network A | Direct |
|     *     |   Rb   |

**Routing table for PC 4**

|Destination|  Next  |
|-----------|--------|
| Network B | Direct |
|     *     |   Rb   |

**Routing table for PC 5**

|Destination|  Next  |
|-----------|--------|
| Network B | Direct |
|     *     |   Rb   |

**Routing table for Rb**

|Destination|  Next  |
|-----------|--------|
| Network B | Direct |
|     *     |   Ra   |

Suppose the Host PC 1 in network A want to send ICMP ping packet to host PC 5 in network 5
![Week04 routing screenshot](./images/week4-task4-packet.png)

![Week04 routing packet_diagram](./images/week4-task4-packet.drawio)

**IP Address Lookup**

online platform for looking up IP = https://whatismyipaddress.com/

The IP address of my home PC shows the following
* IP address: 49.193.84.37
* Counntry : Australia
* Region: Queensland
* City: Brisbane 

My exact location is at Brisbane, Australia and the loopup resulted the same location. Therefore, the identification accurately matches

THe IP address of my phone are as follows:
* IP address: 211.30.130.5
* Country: Australia
* Region: New South Wales
* City Sydney

The location from my phone does not matches with my actual location.

**IP Addresses, VPNs and Contract Cheating**

**a) What are the reasons for and against bypassing geolocation (or geo-blocking) services with a VPN?**
Ans: Reasons for Geolocation services with a VPN <br>
 - Bypass geoblocking thus encourage accessiblity to more resources.
 - Able to download APP and software not available in one's country
 - It offers a bunch of other features in addition to geoblocking <br>
   Reasons agaist Geolocation services with a VPN <br>
 - The good VPN  aren’t free
 - Impersonating and illeaglly gaining access to other's contains
 - The App requires admin access to install <br>
 
**b) What are the reasons for and against a university using IP addresses to identify possible contract cheating?**
Reasons for Using IP Addresses: 
- To track multiple submissions from same IP address.
- To verify the location.
- To detect anomalies such as a student submitting work from different country during in person exam.
Reasons agaist Using IP Address:
- IP addresses are not always reliable, they can mask their true IP addresses making it difficult to accurately identify their location.
- Monitoring IP addresses can raise privacy concerns among students.
- It will be expensive.
- 
**c) What advice would you give future students regarding using a VPN while studying in Australia?**
- Choose well established and has strong encryption.
- Check with the policy of the university whether you are allowed to use.
- Stay updated with the regulations. Regulations can change, and staying informed will help you make informed decisions regarding your online privacy and security. <br>



