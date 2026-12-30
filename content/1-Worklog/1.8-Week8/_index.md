---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Week 8 Objectives:

* Study and execute labs of AWS CloudWatch
* Study AWS DynamoDB
* Study and execute labs of AWS EC2 Auto Scaling
* Conceptualize game graphic assets

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   |  Learn CloudWatch Fundatmentals <br> Execute labs of AWS CloudWatch | 12/07/2026 | 12/07/2026      | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/) <br> [CloudWatch Features](https://aws.amazon.com/cloudwatch/features/)|
| 2   | Learn DynamoDB Fundatmentals: `Core Components`, `Primary Key`, `Secondary Index`, `Naming Rules and Data Types`, `Read Consistency`, and `Read/Write Capacity Mode`   | 12/08/2026| 12/08/2026     | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) <br> [DynamoDB Introduction](https://000060.awsfcaj.com/1-introduce/)|
| 4   | Learn and Execute labs of AWS EC2 Auto Scaling  | 12/10/2026 1| 12/10/2026      | [Amazon EC2 Auto Scaling](https://000006.awsfcaj.com/)|
| 5   | Discuss the art style for the project with team members <br> First conceptualize the game graphic assets | 12/11/2026| 12/11/2026     |  |


### Week 8 Achievements:
* Understand the fundamentals of AWS CloudWatch:
  * **Definition:** An AWS service that monitors, collects metrics/logs of other ultilizing AWS resources and application, graphs, and alarms users when something is out of place.
  * **Several Main Features:** 
    * `Metric`: Time series of numbers, e.g. `CPUUtilization` of an EC2 instance. It lives in a namespace and is identified by its dimension 
    * `Logs`: Collects and stores log events in `Log Groups` and `Log Stream`. User can query to view them in `Logs Insight`
    * `Alarms`: Monitor changes in one or multiple metrics before sending alarms via **Amazon SNS** when the threshold is met
    * `Dashboard`: 	Custom pages of graphs and alarm widgets.

* Understand the fundamentals of AWS DynamoDB:
  * **Definition:** A fully managed, serverless, and distributed NoSQL database service, capable of fast and predictable performance with seamless scalability
  * **Core Component:**
    * `Table`: A collection of items where data are stored
    * `Item`: Similar to the concept of records, rows, or tuples in other databases. Each table can have zero or more items.
    * `Attribute`: Similar to columns in relational databases, each item can have one or more attributes.
  * **Primary Key:** A unique identification for each item in a table. DynamoDB supports two types of primary keys.
    * `Partition`: Simple unique primary keys
    * `Composite`: Has two key attributes of `Partition` and `Sort` keys. It provide more flexibility in querying to users.
  * **Secondary Index:** Instead of relying entirely on primary keys, a table can be queried through alternative attributes. 
  * **Naming Rules and Data Types:** 
    * `Naming Rules`: Names are case-senstive, must be encoded with `UTF-8`, and have the length from 3 to 255 characters.
    * `Data Types`: DynamoDB supports multiple data types for table attributes (`Scalar`, `Document`, `Set`).
  * **Read Consistency:**
    * `Eventually Consistent Reads`: May return stale information if a writing operation just milliseconds ago
    * `Strongly Consistent Reads`: Always return the latest data.
  * **Read/Write Capacity Mode:**  
    * `On-demand` Mode: DynamoDB flexibly adapt to real-time changes and offers users pay-on-demand price.
    * `Provisioned` Mode: DynamoDB automatically scales based on specified configurations.

* Learned the benefits of EC2 `Auto Scaling Group (ASG)`:
  * **High Availability:** Ensure the application alway available to users by automatically replacing failing instances.
  * **Flexible Scalability:** Automatically scale in and out the number of instances according to actual demands, which optimizes budget.
  * **Efficient Load Distribution**: By combining with Elastic Load Balancer, ASG help distribute the load evenly among instances, preventing overload on any particular server.
  * **Cost Savings**: Only utilizes the right amount of resources to avoid wasting during low traffic. 
  * **High Automation**: Reduce manual infrastructure management.

* Understand how to use AWS CloudWatch for logging, monitoring, analyzing, and sending alarms when anomalies appear.
* EC2 Instances successfully scaled up when using a program to simulate high traffic.


### Week 8 Screenshots
#### CloudWatch Lab
##### Lab preparation

![Stack created](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-CloudFront_Created.png)

##### Metrics
* View metrics <br>
![View CPUUtilization Metrics](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-View_Metrics.png)

* Search Expression <br>
![Search Expression](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Search_Expressions.png)

* Math Expression <br>
![Math Expression](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Math_Expressions.png)

* Dynamic Label <br>
![Dynamic Label](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Dynamic_Lable.png)

##### Logs
* Log Groups and Log Streams <br>
![Filter Logs](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Filter_Logs.png)

![Filtered by SSM](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-SSM.png)

* Set event expiration to a week successfully <br>
![Set event expiration to a week successfully](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Retention_2.png)

![Simulate Messages](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Simulate_Message.png)

![Messages Visualization](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Visualize_Messages.png)

##### Alarm
![Set CloudWatch Alarm](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Alarm.png)

![Set CloudWatch Alarm](/images/1-Worklog/1.8-Week8/CloudWatch/CloudWatch_Lab-Alarm_Sent.png)

#### EC2 Auto Scaling Labs
##### VPC Setup
![Create Lab VPC](/images/1-Worklog/1.8-Week8/EC2/EC2-VPC.png)

##### Instances Setup
![Launch EC2 Instance](/images/1-Worklog/1.8-Week8/EC2/EC2-Instance.png)

![Launch RDS DB Instance](/images/1-Worklog/1.8-Week8/EC2/EC2-DB_Instance.png)

##### Database and Lab Website Deployment
![DB Set-up](/images/1-Worklog/1.8-Week8/EC2/EC2-DB_Setup.png)

![Running Website](/images/1-Worklog/1.8-Week8/EC2/EC2-Web.png)

##### CloudWatch

![CloudWatch verification](/images/1-Worklog/1.8-Week8/EC2/EC2-CW_Setup.png)

##### AMI
![CloudWatch verification](/images/1-Worklog/1.8-Week8/EC2/EC2-AMI.png)

##### Load Balancer
![Target Group](/images/1-Worklog/1.8-Week8/EC2/EC2-TG.png)

![Load Balancer](/images/1-Worklog/1.8-Week8/EC2/EC2-LB.png)

##### Auto Scaling Group
![ASG](/images/1-Worklog/1.8-Week8/EC2/EC2-ASG.png)

##### Simulate
![Simulate traffic](/images/1-Worklog/1.8-Week8/EC2/EC2-M_Test.png)

![Traffic Spike](/images/1-Worklog/1.8-Week8/EC2/EC2-Spike.png)

![Alarm Email](/images/1-Worklog/1.8-Week8/EC2/EC2-Spike.png)

### Goals for Week 9:
* Learn how to draw 2D game map assets
* Build 2D map tiles
* Deploy new graphic assets and map to S3
* Test the new map by playing matches in the website