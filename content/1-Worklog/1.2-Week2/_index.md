---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---


### Week 2 Objectives:

* Learn and execute labs of AWS VPC
* Learn AWS EC2

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | <ul><li>Learn VPC terminologies: `Subnet`, `Route table`, `Internet Gateway`, `NAT Gateway`</li> <li> Learn VPC Firewall: `Security Group`, `Network ACLs`, `Resource Map` </ul>| 10/26/2026 | 10/26/2026      | [AWS Virtual Private Cloud](https://www.youtube.com/watch?v=O9Ac_vGHquM) <br> [VPC Introduction](https://000003.awsfcaj.com/1-introduce/) <br> [Firewall in VPC](https://000003.awsfcaj.com/2-firewallinvpc/)
| 2   | <ul><li> Setup basic `VPC` and its components (`Subnet`, `Internet Gateway` (IGW), `Route Table`, `Security Group`, `Flow logs`) <li> Deploy and assign a simple EC2 instance to created VPC</ul>| 10/27/2026 | 10/27/2026      | [VPC Preparation](https://000003.awsfcaj.com/3-prerequisite/) <br> [Deploy Amazon EC2 Instance](https://000003.awsfcaj.com/4-createec2server/) |
| 3   | Setup Site-to-site VPN Connection | 10/28/2026  | 10/28/2026      | [Setting Up Site-to-site VPN Connection in AWS](https://000003.awsfcaj.com/5-vpnsitetosite/) |
| 4   | Learn EC2 Fundamentals | 10/29/2026 | 10/29/2026      | [Amazon Elastic Compute Cloud Introduction](https://000004.awsfcaj.com/) |
| 5   | Participte AWS October Community Day| 10/31/2026 | 10/31/2026      |  |


### Week 2 Achievements:

* Understand VPC fundamentals:
  * **Definition**: A service to provision a logically isolated AWS cloud section and launch AWS resources in a defined virtual network with specific configurations
  * **Network Component**: 
    * `Subnet`: A segment of `IP` Address range within a `VPC`, defined by a CIDR block, such as `10.0.1.0/24`.
    * `Route Table`: A critical VPC component to direct traffic, based on a set of rules.
    * `Internet Gateway` (IGW): An essential component to allow resources commincating with the Internet.
    * `NAT Gateway`: An AWS-managed service to let resources in private subnets connect to the Internet.
  * **Firewall**:
    * `Security Group`: A virtual firewall runs at the instance level and allows users to configure inbound-and-outbound traffic rules.
    * `Network ACLs`: An additional security layer of VPC runs at the subnet level to control traffic entering and leaving subnet.
    * `Resource Map`: Visualize the traffic route between subnets and the Internet

* Understand EC2 Fundamentals:
  * **Definition**: An AWS service provides on-demand and scalable computing capacity, which customers can deploy a virtual server without investing in traditional hardware.
  * **Instance Type**: A selection of options that determines virtual server's hardware configurations. An instance type defines these attributes:
    * `Compute`: CPU options, such as `Intel` and `AMD`
    * `Memory`: RAM allocation
    * `Storage`: Local instance store volume and performance
    * `Network Performance`: Bandwidth capabilities.
  * **Security and Access Management**: EC2 has multiple security mechanisms (`Key pairs`, `Security Group`, `IAM Roles`, `Network ACLs`)
  * **Key Features**:
    * Auto scaling both horizontally and vertically
    * Multiple Network Configuration Options 
    * High Availability
    * Flexible Resource Management
    * Various Monitoring and Protection Options
* Successfully set up basic VPC and connect it to a simple EC2 instance
* Understand how to connect to an EC2 instance from a personal pc
* Understand how to launch, connect, and customize Linux and Window EC2 Instance
* Learn more strategies to choose suitable AWS services after the event

{{% notice warning %}} 
⚠️ **Note:** Add more screenshots
{{% /notice %}}

### Week 2 Screenshots
#### Prepare the first VPC
![First VPC](/images/1-Worklog/1.2-Week2/VPC_Lab-First_VPC.png)

![Connect to VPC using MobaXterm](/images/1-Worklog/1.2-Week2/VPC_Lab-Connect_to_VPC.png)

### Goals for Week 3:
* Execute labs of AWS `Elastic Compute Cloud (EC2)`
* Learn and execute labs of AWS `Relational Database Service (RDS)`
* Planning for the workshop project with other team members
