---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---


### Week 7 Objectives:

* Deploy project's resources to an EC2 instance to test connection from two machines
* Study and execute labs of AWS S3
* Study and execute labs of AWS CloudFront
* Relocate project's graphic resources from EC2 instance to S3 Bucket
* Attend Event of **AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City**

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | <ul><li>Deploy project resources to an EC2 instance </li> <li>Test connection between two machines through EC2 Instance Public IPv4</li></ul> | 11/30/2026| 11/30/2026     |
| 2   | Study and execute labs of AWS S3 | 12/01/2026 | 12/01/2026      | [Static Website Hosting with Amazon S3](https://000057.awsfcaj.com/)|
| 3   | Study and execute labs of AWS CloudFront | 12/02/2026 | 12/02/2026      | [CloudFront with S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 4   | <ul><li>Move project graphic resources from EC2 to S3</li> <li>Create and calibrate connection between CloudFront and S3</li> <li> Conduct simple tests from two machines using CloudFront's generated URL</li></ul>  | 12/03/2026 | 12/03/2026      | |
| 6   | Attend Event of **AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City**| 12/05/2026 | 12/05/2026      |  |


### Week 7 Achievements:
* Understand the primary goal of `S3`: A service to store data, known as objects, having various sizes within a bucket.
* Understand that S3 offers the guarantee of scalability, data availability, security, and performance
* Know the fundamental difference between S3 Bucket and S3 Objects:
  * **S3 Bucket:** The top container, uniquely named across all AWS accounts worldwide, containing objects, and locating in a specific AWS region. 
  * **S3 Object:** The actual file or data stored inside a bucket, uniquely named inside that bucket.

* Understand the basic security practice of AWS S3 and CloudFront:
  * **AWS S3:** Must not expose buckets or any object into the Internet, unless extremely necessary.
  * **AWS CloudFront:** Acts as a bridge between users/the Internet and the static website using S3, prevents malicious connections, authenticates users, and accelerates connection.

* Successfully upload game files to an EC2 instance.
* Succesfully play a full match with other member using a different machine
* Can access the game use CloudFront URL after relocating game graphic's resources and script to S3
* Grasp how to integrate AI Agent, Kiro, to software development during the event


### Week 7 Screenshots
#### AWS S3 Labs
* S3 First bucket <br>
![First bucket](/images/1-Worklog/1.7-Week7/S3_Lab-First_Bucket.png)

* Upload resources to S3 bucket <br>
![Upload resources to S3 bucket](/images/1-Worklog/1.7-Week7/S3_Lab-Upload_Resources.png)

* Edit Static Website Hosting <br>
![Edit Static Website Hosting](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Hosting.png)

![Edit Static Website Hosting Successful](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Hosting_Success.png)

* Make website public <br>
![Make resources public](/images/1-Worklog/1.7-Week7/S3_Lab-Make_Public.png)

![Make resources public successful](/images/1-Worklog/1.7-Week7/S3_Lab-Make_Public_Successful.png)

* Access Website using S3 <br>
![Access Website using S3](/images/1-Worklog/1.7-Week7/S3_Lab-S3_Website.png)

#### AWS CloudFront (Part of S3)
* Name CloudFront <br>
![Name CloudFront](/images/1-Worklog/1.7-Week7/S3_Lab-CloudFront_1.png)

* Create CloudFront <br>
![Create CloudFront](/images/1-Worklog/1.7-Week7/S3_Lab-CloudFront_2.png)


* Edit Bucket Policy <br>
![Edit Bucket Policy](/images/1-Worklog/1.7-Week7/S3_Lab-Edit_Bucket_Policy.png)


#### S3 Versioning
* Update new index.html<br>
![Upload new index.html](/images/1-Worklog/1.7-Week7/S3_Lab-S3_New_Version.png)

* Show index.html versions<br>
![Show versions](/images/1-Worklog/1.7-Week7/S3_Lab-Show_Versions.png)

* New title version<br>
![New title](/images/1-Worklog/1.7-Week7/S3_Lab-S3_New_Version.png)

#### Deploy project's resources to EC2 Instance and Test connection
* Deploy prototype's resources (WebGL and Dedicated Linux Server) to EC2 Instance <br>
![Deploy prototype's resources (WebGL and Dedicated Linux Server)to EC2 Instance](/images/1-Worklog/1.7-Week7/Deploy_Game_Resources.png)

* Prototype Game Menu with IPv4 <br>
![Prototype Game Menu with IPv4](/images/1-Worklog/1.7-Week7/Game_Menu.png)

* Ingame match <br>
![Ingame match](/images/1-Worklog/1.7-Week7/Ingame_Match.png)

* Ingame match from two machines <br>
![Ingame match from two machines](/images/1-Worklog/1.7-Week7/Real_Ingame_Match.png)

### Goals for Week 8:
* Study and execute labs of AWS CloudWatch
* Study and execute labs of AWS DynamoDB
* Study and execute labs of AWS EC2 AutoScaling