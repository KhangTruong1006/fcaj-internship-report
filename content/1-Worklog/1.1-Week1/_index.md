---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---


### Week 1 Objectives:

* Study and getting similar with AWS
* Learn and execute labs of AWS IAM
* Learn and execute labs of AWS Billing and Budget

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 1   | - Get familiar with workplace environment <br> - Create AWS free-tier account <br> - Execute five tasks to receive additional $100 | 10/19/2026 | 10/19/2026 |[AWS FREE TIER 2026](https://000001.awsfcaj.com) <br> [Create your AWS account to claim $100 credit](https://000001.awsfcaj.com/3-chiến-lược-nhận-đủ-200-credit/)|
| 2   | - Learn theories of AWS: `Cloud Computing`, `AWS global infrastructure`, `Management Tools`, `Cost Optimization`| 10/20/2026 | 10/20/2026      | [What is Cloud Computing?](https://youtu.be/HxYZAK1coOI?si=F_xCS8fKtIYPKMlH) <br> [AWS Global Infrastructure](https://youtu.be/pjr5a-HYAjI?si=eQrdfNleCuHz_DP8) <br> [AWS Management Tools](https://youtu.be/2PQYqH_HkXw?si=X6rUfZPPEVTVJeM0) <br> [AWS Cost Optimization](https://youtu.be/IY61YlmXQe8?si=6XPJDVJQHpX6jORc)|
| 3   | Learn four types of AWS budget: `Cost`, `Usage`, `RI` (Reservation Instance), `Saving Plan` <br> Execute labs of cost management| 10/21/2026 | 10/21/2026 | [Cost Managment With AWS Budget](https://000007.awsfcaj.com/) |
| 4   | - Learn the fundamentals of AWS IAM: `User`, `User Group`, `Policy`, `Role`| 10/22/2026 | 10/22/2026 | [Access Management With AWS Identity and Access Managment (IAM)](https://000002.awsfcaj.com) |
| 5   | - Execute IAM Labs:<br> <ul> <li> Create `Admin Group`, `Admin Role`, `Operator User`</li> <li>Create and Login  `Admin User`</li> <li> Grant permission to `Operator User` and switch between `Admin User`</li> </ul> | 10/23/2026 | 10/23/2026      | [Create IAM Group and IAM User](https://000002.awsfcaj.com/2-create-admin-user-and-group/) <br> [Create IAM Role and IAM User](https://000002.awsfcaj.com/3-aws-role/) <br> [Switch Role](https://000002.awsfcaj.com/4-switch-roles/)|


### Week 1 Achievements:

* Successfully created and configured an AWS Free Tier account.
* Getting familar with AWS Console
* Understood AWS fundamentals: 
  * **Cloud**: On-demand distribution of IT resources via the Internet, with the model of pay-as-you-go.
  * **Global Infrastructure**: Servers distributed into geographic hierarchy
    * `Region`: A geographic area (e.g. `ap-southeast-2 – Sydney`), and each has at least three AZs
    * `Availability Zone (AZ)`: Contains one or more servers within that AZ
    * `Edge Location`: Provide AWS Services at lowest, possible latency (e.g `CDN CloudFront caching`)
* Understand the difference between IAM terminologies:
  * `IAM User`: Individual user/account with permanent credentials
  * `IAM Group`: Collections of users with similar permission
  * `IAM Policy`: Document to define access permission and can be assigned to IAM Group, User, or Roles.
  * `IAM Role`:  Flexible methods to grant temporary access permission
* Understand the diffrence between four types of budget:
  * `Cost`: Alerts users when total cost reach the predefined threshold
  * `Usage`:  Alerts users when total usage of **selected service** reach the predefined threshold
  * `RI` (Reservation Instance): Alerts users according to the usage of prepaid service
  * `Saving Plans`: Alerts users according to the usage of specific services in saving plans

* Successfully create IAM user, groups, and roles
* Can login and switch between different IAM user with different permission
* Create and implement monthly budget to monitor service cost usage.

### Week 1 Screenshots
#### Tasks to receive $100
![Finished tasked to get $100](/images/1-Worklog/1.1-Week1/finished_tasks_to_get_100.png)

#### Billing and Budget Labs
![Four Budget Types](/images/1-Worklog/1.1-Week1/budget_types.png)

#### IAM Labs
![IAM Lab - Users](/images/1-Worklog/1.1-Week1/IAM_Lab-Users.png)

![IAM Lab - Roles](/images/1-Worklog/1.1-Week1/IAM_Lab-Roles.png)

![IAM Lab - Policy](/images/1-Worklog/1.1-Week1/IAM_Lab-Policy.png)

* Access AWS Console as `OperatorUser`:
![IAM Lab - Access as an operator](/images/1-Worklog/1.1-Week1/IAM_Lab-Operator_User.png)
### Goals for Week 2:
* Learn and execute labs of AWS `Virtual Private Cloud (VPC)`
* Learn and execute labs of AWS `Elastic Compute Cloud (EC2)`
