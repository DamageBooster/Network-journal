# Week 07 Tutorial Activities
## Task 2. Login to Microsoft Learn on Demand
- performed the task of login activity to the URL : https://msle:learnondemand.net/ using the key 4467F391004D4F73

## Task 3. Create an Azure Resource

![Reosurce_Created](./images/azure-resource-task3.png)
**The resources created**
- my-VM-37354460                                          Virtual machine : this resoure is the created virtual machine
- my-VM-37354460-ip                                       Public IP address : this is the acquired public IP address that is 172.210.177.99
- my-VM-37354460-nsg                                      Network security group : the network security group is for securtiy purpose with was set to 0 inbound and 0 outbound.
- my-VM-37354460-vnet                                     Virtual network : is the address space of VM which is 10.0.0.0/16
- my-vm-37354460296_z1                                    Network Interface : is the private IPv4 Address within the virtual machine (10.0.0.4)
- my-VM-37354460_disk1_e8e1cdbc45f847bcac356b0474304595   Disk : disk size fir the virtual machine which is 30 GiB

## Create an Azure Virtual Machine and Allow Web Access

*az command to create a VM*<br>
az vm create \
--resource-group myRGKV-lod37355411 \
--name my-VM-37355411 \
--image Ubuntu2204 \
--admin-username azureuser \
--generate-ssh-keys

*updates apt cache, install nginx, set the home page*
az vm extension set \
--resource-group myRGKV-lod37355411 \
--vm-name my-VM-37355411 \
--name customScript \
--publisher Microsoft.Azure.Extensions \
--version 2.1 \
--settings '{"fileUris":["https://raw.githubusercontent.com/MicrosoftDocs/mslearn-welcome-to-azure/master/configure-nginx.sh"]}' \
--protected-settings '{"commandToExecute": "./configure-nginx.sh"}'

**Public IP address of the vm: 20.242.38.241**

![website_on_cloud](./images/azure-resource-task4.PNG)

allowing rule to add HTTP port 80 so that anyone can access the website using TCP <br>
allowing rule to add SSH port 22 to allow ssh access using TCP

## task 5

URL to access the image : https://cloudshell37356032.blob.core.windows.net/cqu-image/BNE%20Campus%2017_013.jpg

![image_screenshot](./images/week7-task5.png)

![image_screenshot](./images/week7-task5-2.png)

## task 6

1. Read-Only Lock: restricts any modifications or deletions of a resource.<br>
The read-only lock prevents any create or update operations on the storage account, so you're unable to create a storage container.<br>
2. delete lock: A delete lock, on the other hand, is specifically designed to prevent the deletion of a resource, but it allows other types of modifications to the resource.

## task 7

|     Items           |                Specification               | cost |
|---------------------|--------------------------------------------|------|
| Consumer desktop PC | Lenovo ThinkCenter M70q,16GB RAM,512GB SSD | $889 |
|       server        |   Dell PowerEdge R350, 16RB RAM, 600GB HDD | $4389 |
|       cloud VM      |   1 A2m v2 (2 Cores, 16 GB RAM), 512GB HDD | Monthly $126.53 |

*Trade offs, advantages and disadvantages*
<b>Consumer Desktop PC:</b>

Advantages:
Cost-effective for personal use.<br>
Provides full control and customization. <br>
Suitable for personal computing tasks like web browsing, office work, gaming, etc.<br>
Disadvantages:
Limited scalability and performance compared to other options. <br>
Manitenance cost to be beared by the individual. <br>
Back up plan required. <br>

<b>Server:</b>

Advantages:
Made for high-performance computing and multitasking.<br>
Offers centralized storage, processing power, and resources for multiple clients or users.<br>
Can handle heavy workloads, such as hosting websites, databases, and applications.<br>
Disadvantages:
High maintenance costs for hardware and infrastructure setup.<br>
Requires IT expertise for maintenance, security, and troubleshooting.<br>
Limited mobility and flexibility.<br>

<b>Cloud VM (Virtual Machine):</b>

Advantages:
On-demand scalability, allowing resources to be scaled up or down as needed. <br>
Pay-as-you-go pricing model, reducing upfront costs and allowing for cost optimization.<br>
Easy deploy over internet access.<br>
Disadvantages:
Reliance on internet connectivity<br>
Security concerns related to data privacy, and potential breaches.<br>
Limited customization and control over underlying hardware.<br>
In summary, the choice between consumer desktop PCs, servers, and cloud VMs depends on factors such as budget, scalability, performance requirements, and IT expertise. Consumer desktop PCs are suitable for individual uses, while servers are ideal for centralized computing and hosting applications. Cloud VMs offer scalability, flexibility, and cost-effectiveness but may require trade-offs in terms of control and security.
