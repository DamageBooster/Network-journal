### Week 10 Tutorial Activities
## task 2 Encrypt a File
![encrypted_file](./images/week10-task2.png)

The secret key can be shared using physically in person. The in person approach fails when the person intended to send the message lives extensively far from sender's location. Therefore, the recommendated means to share the secret password is via whatsapp or messanger APP's disappearing message which automatically deletes once the receive receives it with in a specific time.

## task3 
![encrypted_file_linux](./images/week10-task3.png)

The password stored in /etc/shadow is encrypted using the Hash algorithm called case 1 = MD5<br>
*Salt* are the random values that are attached to the password.<br>
Therefore, the output hash value, is calculated by combining the user password with *salt*<br>
The actual password is not stored because, the attacker when trying to access the password he/she will see hash values<br>
the Salt value makes the attacker hard to crack the code. Thats why the password is not stored.

## task 4 Essential Eight Mitigation Strategies
*discussed with project member Dechen Choden student ID 12248093*
1. Mitigation Strategy Specific to Preventing Malicious Insiders:
   **Personnel management**<br>
   e.g. ongoing vetting especially for users with privileged access, immediately disable all accounts of departing users, and remind   users of their security obligations and penalties.
   In the project the staff members record in the system will be up-to-date and privileged users will be audited time to time. The outgoing staff member's records will be permanently deleted from the system.
   I chose this because this stategies one at the base level for mitigating the threat which can be achieved if carefulled.

3. Mitigation Strategies to Limit the Extent of Cyber Security Incidents:
   **Restrict administrative privileges to operating systems and applications based on user duties.** <br>
   Regularly revalidate the need for privileges. Don’t use privileged accounts for reading email and web browsing.
   In the project we considered that access to data must be validated and used only by identified individuals. The privilege users will not be used extensively.<br>
   I chose this because this stategies of mitigating the threat can be achieved with user awareness and proper training.
   

5. Mitigation Strategies to Limit the Extent of Cyber Security Incidents:
   **Software-based application firewall, blocking incoming network traffic** <br>
   that is malicious/unauthorised, and denying network traffic by default (e.g. unneeded/unauthorised RDP and SMB/NetBIOS traffic).
   the system in the project should have software-based application firewall like antivirus installed so that unauthroized access and traffic can be avoided.
   I chose this because this stategies as installation of software-based application for system falls right into budget in order to achieve data security.

7. Mitigation Strategies to Recover Data and System Availability:
   **Regular backups**<br>
   of important new/changed data, software and configuration settings, stored disconnected, retained for at least three months. Test restoration initially, annually and when IT infrastructure changes.
   All the data generated in the system need to be properly back up to have redundancy in case of system failure for smooth operation of business.
   I chose this because system being a machine can fail due to vaiorus factor thus, redundancy is must and needs to be considered.

5. Mitigation Strategies to Recover Data and System Availability:
   **Business continuity and disaster recovery plans**<br>
   which are tested, documented and printed in hardcopy with a softcopy stored offline. Focus on the highest priority systems and data to recover
   There should be back up for back up plan. Therefore, we considered keep the data to be documented printed and stored in offline in case of natural disaster, or other factor affect the continuity of business.'
   The consideration of plan B if plan A fails should be the main focus as an IT professional therefore, i chose this strategy.

# Explore and Select NIST Controls
Six different controls
1. Account Management (Family: AC, base control AC-2)
   - Account Managment is essential to define the group and roles or useer accessing the sytem.
   - In the project not all users are able to access the system randomly.
     IT can access based on the role thats given, Staff can access their details, salary info, finance has access to employee and finance etc.
2. Information Exchange (Family: CA, base control CA-3)
   - Information exchange should be supervised since anyone can exchange data between user and system. Unauthorized data exchanges should be restricted and monitored at all times.
   - In the project the staff members have physical drive or any kind while accessing the system in order to prevent data leakage.
3. Timely Maintenance | Predictive Maintenance (Family:MA, base control MA-6)
   - system maintenance should be consider the top priority since the maintenance helps system to be functionally throughout. Any failure in the system can cause disrupt in business processes.
   - In the project the system is maintained timely every 6 months for smooth operation. along timely back up.
4. Security Categorization (Family: RA, base control RA-2)
   -categorizing the system and information it process, stores and transmits is crucial for data integrity. We do not want financial data visisble to employee and supplies and network infrastructure details visible to HR personnel.
   - This is important and in the project along with the group and role identification the securtiy categorization is also considered to protect data integrity
5. System Monitoring (Family: SI, base control SI-4)
   -  even though many securtiy protocols are followed and implemented there is always a time where system is tempered unintentionally. Therefore system monitoring is must in order to mitigate unauthrorize access to system.
   -  In the project we placed cctv camera to identify any loose ends and addtionally system tracking and log file handler to be implemented to track the system assessibility outside the network through MAC filter facility.
6. Device Identification and Authentication | Device Attestation (Family: IA, base control IA-3)
   - Device identification and authentication is required to identify whether the device trying to connect to system is authentic. only Devices allowed within the system can be allowed to access the information.
   - in the project for the customer to access the wifi guess SSID is provided which is in different network to access the interent. All and devices apart from cusomters are registered within the network using the MAC id filter.
## task 6
![ssh_to_openWRT](./images/week10-task6.png)
1. install Putty on the device and open PuTTYgen
2. click generate button after selecting the EdDSA which is = Ed25519
3. save the Private key and copy the public key
4. Go to browser and type 192.168.56.2:81 management link for openWRT (openWRT should be running in VM)
5. login using root and password student
6. goto system > administration > SSH keys > paste the public key > hit add key
![ssh_to_openWRT](./images/week10-task6-2.png)
7. open PuTTY and on the left hand side under connection got to SSH > Auth > Credentails > browse for the public key file
![ssh_to_openWRT](./images/week10-task6-3.PNG)
![ssh_to_openWRT](./images/week10-task6-4.PNG)
8. go to session in PuTTY and add 192.168.56.2 and click open.
9. login and root and with out password it opens with public key
![ssh_to_openWRT](./images/week10-task6-5.png)
    

 


