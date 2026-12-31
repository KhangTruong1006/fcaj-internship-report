---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Week 3 Objectives:

* Execute labs of AWS EC2
* Learn and Execute labs of AWS RDS
* Discuss, brainstorm ideas, and plan the workshop product with other team member



### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | Execute hands-on labs of EC2: <ul><li>Launch `Window` EC2 instance</li> <li> Launch `Linux` EC2 instance</li> <li> Study basic EC2 console operations</li> <li>Deploy User Management Application on Linux instance </li> <li>Deploy Node.js on Windows instance </li> </ul>  | 11/03/2026 | 11/03/2026 | [Launch Microsoft Windows Server 2025 Instance](https://000004.awsfcaj.com/3-launchwindowsinstance/) <br> [Launch Amazon Linux Instance](https://000004.awsfcaj.com/4-launchlinuxinstance/) <br>  [Amazon EC2 Basic](https://000004.awsfcaj.com/5-amazonec2basic/) <br> [Deploying an AWS User Management Application on Amazon Linux 2023](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/) <br> [Deploying Node.js Applications on Amazon EC2 Windows](https://000004.awsfcaj.com/7-awsfcjmanagement-windows/) <br> |
| 2   | Study AWS RDS fundamentals | 11/04/2026 | 11/04/2026      | [Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com/) |
| 3   | Execute RDS Labs: <ul><li> Create database's `VPC`, `Security Group`, and `Subnet group`</li> <li>Create database and EC2 instances</li> <li>Connect to `RDS` via `EC2` instance and deploy applications</li></ul> | 11/05/2026 | 11/05/2026      | [RDS Prequistic](https://000005.awsfcaj.com/2-prerequiste/) [Create RDS database instance](https://000005.awsfcaj.com/3-create-rds/) [Launch EC2 Instance](https://000005.awsfcaj.com/4-create-ec2/) [Application Deployment](https://000005.awsfcaj.com/5-deploy-app/)|
| 4   | Meet and discuss workshop ideas with other team members | 11/06/2026 | 11/06/2026      |  |
| 5   | Planning for the workshop project: <ul><li>AWS services will be used in the workshop</li><li> Product's intended functionalities</li> <li>Workshop MVP</li><li>Timeline and deadline of each development phase</li></ul>   | 11/07/2026 | 11/07/2026      |  |

### Week 3 Achievements:
* Understand how to start EC2 instances
* Understand how to manage and control an EC2 instance, such as modifying type, using AWS Console\
* Understand that AMI reduces the manual steps of duplicating an instance
* Successfully connect to EC2 instances through either personal desktop terminal or Remote Desktop Control (RDP)
* Successfully manipulate EC2 instances to download resources to it 

* Understand the main goals of AWS RDS:
    * **Definition**: an AWS services lets customers deploy and manage relational databases, suited for structured and relational data storage requirements.
    * **Supported System:**
        * Amazon Aurora
        * MySQL
        * MariaDB
        * Oracle
        * SQL Server
        * PostgreSQL
    * **Main Features:**
        * Multiple storage options (e.g. `General Purpose SSD (gp3/gp2)`, `Provisioned IOPS SSD (io1/io2)`)
        * High availability and disaster recovery
        * Various security features (e.g. `Encryption at rest` or `SSL/TLS encryption`)
        * Flexible Scalability

* Every team member agreed on developing a simple 2D web-based online boxing game. 
* The core mechanics/systems were agreed on:
    * `Attacking`: Light, Medium, and Heavy Punch
    * `Defending`: Ducking and Blocking
    * `Movement`: Speed changes on whether the character is attacking or defending
    * `Health`: Inflict other player's health and cannot regenerate
    * `Staminia` : Cost stamina depends on attacking types and regenerate after a set period
    * `Timer`: A match only lasted for 1 minute and 30 seconds
    * `Menu`: Player can join or leave a match through buttons

* Everyone agreed to deliver MVP in seven weeks
* Get assigned to develop the game core mechanics


### Week 3 Screenshots
#### EC2 Labs
* Windows and Linux Instances <br>
![Windows and Linux Instances](/images/1-Worklog/1.3-Week3/EC2_Lab-Instances.png)

* Connect to Windows EC2 instance via Remote Desktop Protocal (RDP) <br>
![Connect to Windows EC2 instance via RDP](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_RDP.png)

* Connect to Linux EC2 Instance via MobaXterm <br>
![Connect to Linux EC2 Instance via MobaXterm](/images/1-Worklog/1.3-Week3/EC2_Lab-Linux_MobaXterm.png)

* Create Windows EBS instance snapshot <br>
![Windows instance snapshot](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_Snapshots.png)

* Create Windows Amazon Machine Image (AMI) <br>
![Windows AMI](/images/1-Worklog/1.3-Week3/EC2_Lab-Windows_AMI.png)

* Connect to Windows AMI Instance via RDP <br>
![Connect to Windows AMI Instance via RDP](/images/1-Worklog/1.3-Week3/EC2-Lab-Windows_Server_AMI.png)

#### RDS Labs

![RDS Instance](/images/1-Worklog/1.3-Week3/RDS_Lab-Instance.png)


### Goals for Week 4:
* Learn how to develop character's movement and actions in Unity Engine
* Develop Character/Fighter Mechanics:
    * `Movement`: Moving left and right
    * `Defense`: Ducking and Blocking
    * `Attack`: Light, Medium, and Heavy punch
* Test character inputs and first mechanices