## week 8 tutorial Activities
## CIA Protections
### list of assets in the network designed for project purpose
1. Business Process Secrets (Coffee machine configuration, cooking ingredients)
  - *Protection*: Confidentiality
  - *Reason*: The busiess process secrets should not be made available for other.
2. Menu details
  - *Protection*: Availability
  - *Reason*: The restuarant menu should be visible for all customers
3. Point of sale
  - *Protection*: Integrity
  - *Reason*: The Point of sale could compromise the customers bank card details therefore, require strong encryption
4. WiFi
  - *Protection*: Integrity
  - *Reason*: WiFi is made available to only the customers with restriction and conditions
5. Storage server
  - *Protection*: Integrity
  - *Reason*: The server should be kept away and secure even the location from possibility of compromisation.
6. Customer Data/Employee Data
  - *Protection*: Confidentiality
  - *Reason*: Unauthorized people should not be able to access customer/employee's data.
7. Router and Switches
  - *Protection*: Availability/Integrity
  - *Reason* : Downtime/hardware failire can disturb operation of network.
8. Printers
  - *Protection* : Availability
  - *Reason* : Somebody might damage printer which would hamper the work.
9. Security camera
  - *Protection* : Availability
  - *Reason* : If the camera is down, there is no recording for the the crime.

## List of threads:
1. Threat Source 1: Malicious Customer/Hackers
   - *Motivation*: They want to steal cusomter details since some customers can be hackers
2. Threat source 2: Malicious Staff member
   - *Motivation*: Internal staff can steal the information and compromise.
3. Threat source 3: software
   - *Motivation*:  Staff memebers can download malicious software accidently which intends to hack the system.
4. Threat source 4: Competitor
   - *Motivation*: To steal the design data or recipe data
5. Threat source 5: Neighbor
   - *Motivation*: To gain access to free Wi-Fi
6. Threat source 6: Natural Disaster
   - *Motivation*: Natural disaster such as fire or earthquake will damage infrastructure and disturb the operation.
  
## Task 4 Explore Vulnerabilities
CVE ID               : CVE-2023-50976<br>
CVE Description      : Redpanda before 23.1.21 and 23.2.x before 23.2.18 has missing authorization checks in the Transactions API.<br>
Date                 : 12/22/2023<br>
CVSS Version 3 Score : 9.8 CRITICAL<br>
CWE (ID and Name)    : CWE-862, Missing Authorization<br>
impact on Confidentiality/Integrity/Availability: Due to the missing authorization the integrity of the product can be compromised confidentaility of the data can leak thus, hamper the availability of serives when required.<br>
Description of the product affected: The Transaction API do not have authorization leading to anyone explloiting the vulnaribilities<br>
Explanation of the vulnerability; detection and/or mitigation techniques: Modify the code of the Transactions API to include proper authorization checks. Authorization checks should verify that the user or client making the request has the necessary permissions to perform the requested operation. This may involve checking user roles, permissions, or access control lists (ACLs).

CVE ID               : CVE-2023-6894<br>
CVE Description      : A vulnerability was found in Hikvision Intercom Broadcasting System 3.0.3_20201113_RELEASE(HIK). It has been classified as problematic. This affects an unknown part of the file access/html/system.html of the component Log File Handler. The manipulation leads to information disclosure. The exploit has been disclosed to the public and may be used. Upgrading to version 4.1.0 is able to address this issue. It is recommended to upgrade the affected component. The identifier VDB-248253 was assigned to this vulnerability.<br>
Date                 : 12/21/2023<br>
CVSS Version 3 Score : 6.5 Medium<br>
CWE (ID and Name)    : CWE-200, Exposure of Sensitive Information to an Unauthorized Actor<br>
impact on Confidentiality/Integrity/Availability: The data manipulated was discloased to user thus, against confidentiality.<br>
Description of the product affected: the log file handler's data are manipulated and disclosed to general user and may use it<br>
Explanation of the vulnerability; detection and/or mitigation techniques: The Upgrading to version 4.1.0 address the issue

CVE ID               : CVE-2023-39340 <br>
CVE Description      :  all versions of Ivanti Connect Secure below 22.6R2 causing Denial of Services<br>
Date                 : 12/20/2023<br>
CVSS Version 3 Score : 7.5 Medium<br>
CWE (ID and Name)    : NVD-CWE-noinfo, Insufficient Information<br>
impact on Confidentiality/Integrity/Availability: The integrity of the system fails since the attacker are able to cause DoS attack. This leads to system unavailability<br>
Description of the product affected: All version of  Ivanti Connect Secure below 22.6R2 lead to DoS (Denial of Service) attack<br>
Explanation of the vulnerability; detection and/or mitigation techniques: Mitigation of DoS attacks involves implementing network filtering, rate limiting, and traffic scrubbing to block or limit malicious traffic. 

## task 5 
The issues with vulnerability disclosures are:
1. the identifies vulnerabilities can at times invlove multiple parties invloved example three to six companies invloved which required permission and authentication on the topic.
2. The delay on the reporting may casue vulnaribilities to be exploit thus, leading to challanging mitigation prodecure.
3. One of the main issue with disclosure is the reputation of the parties invloved. The disclosure may cause damage to the reputation.

