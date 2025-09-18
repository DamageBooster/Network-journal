# Week 2 | Computer Networks and the Internet

The address of our computer can be displayed using the command
**Get-NetIPConfiguration**

![Task2 IP Address](./images/week2_task2_ipconfig.PNG)

The IP address of is of the type IPv4 with address 192.168.0.30 with default gateway address of 192.168.0.1

![Task2 IP address](./images/week2_task2_interfacealias.PNG)

The command Get-NetIPAddress -InterfaceAlias "Wi-Fi" to get the IP address of the wi-fi.

**Task 3** Ping your local Router

The ip address of the router can be fetched using the command Get-NetIPAddress -InterfaceAlias "Wi-Fi". Thus, the router address (default Gateway) is 192.168.0.1

The ping result with the router address can be determined using the command *Test-NetConnection 192.168.0.1*

![Task3 Router address](./images/week2_task3_netconnection.PNG)

For more detailed information we can use the command *Test-Connection 192.168.0.1 -count 16* where 16 represent the number of ping result

![Task3 Router address](./images/week2_task3_testcount.PNG)

The Ping resulted a maximum delays of 7ms and minimum delay of 2ms.

The Reason for such changes in the delays are distance, network bandwidth, packet size, network congestion, routing, etc

**Task 4** Ping your OpenWRT Linux server

The Addresses from the server are:
1. loop back 127.0.0.1/8
2. eth0(broadcast) 08:00:27:b0:70:3b
3. eth1(broadcast) 10.0.3.15/24
4. br-mng  192.168.56.2/24

These information can be obtained using the command *ip addr show* or *ip link*

The packets were captured using the command *tcpdump -i eth0 -n -w myping.pcap 'arp or icmp'* on openWRT server. 

1. -n = used in order to keep the IP raw without converting
2. -w = write command
3. myping.pcap = file name of the captured
4. 'arp or icmp' = specifying what kind of data to be captured.

Once the command is ran in openWRT we need to go back to host and type command *Test-Connection 192.168.56.2 -count 5*

Go back to openWRT and press the key *Cotrl + C* to capture the packets. 

![captured packet](./images/week2-task4-ping.pcap)

**task 5 trace path through the internet**

![trace path through internet](./images/week2-task5-result.PNG)

The ip trace path of the IP address 151.101.2.132 resulted with 0 packet loss with average delay of 9 ms.

**Task 6 Draw a network diagram**

![network diagram](./images/week2-task6-network-diagram.png)

![network diagram](./images/week2-task6-internet-diagram.drawio)

**Task 7 Find address of a website**

![website address](./images/week2-task7-ping-website.PNG)

The ip address is 151.101.98.133 for the website Harvard university with the URL www.harvard.edu
I found the IP address using powershell and using the command *Ping www.harvard.edu*
send 4 packets, received 4 with 0 loss
Average time to respond is 11ms

**Tak 8 home internet connection**

![internet connection home ](./images/week2-task8-speed.PNG)

The internet speed test was performed by two site called OOkla and fast.com

the details of the internet speed test

1. Connection type = Multi
2. ISP = Optus
3. server = Brisbane
4. speed test download (ookla) = 46.27 Mbps
5. speed test upload (ookla) = 17.89 Mbps
6. Speed test download (fast) = 54 Mbps
7. speed test upload (fast) = 19 Mbps

There is slight difference in the speed test becuase of internet traffic which changes in Miliseconds and also the tool used to test the speed. Different tools have their own algorithum of performing the speed test
 

