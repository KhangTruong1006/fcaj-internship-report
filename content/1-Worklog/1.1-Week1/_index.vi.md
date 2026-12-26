---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Học và làm quen với dịch vụ AWS
* Tìm hiểu và làm lab về AWS IAM
* Tìm hiểu và làm lab về AWS Billing and Budget

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Làm quen với môi trường FCAJ <br> - Tạo tài khoản AWS Free tier <br> - Làm năm bài tập để nhận 100$ | 19/10/2026  | 19/10/2026     | [AWS FREE TIER 2026](https://000001.awsfcaj.com) <br> [Tạo tài khoản AWS để nhận 100$](https://000001.awsfcaj.com/3-chiến-lược-nhận-đủ-200-credit/)|
| 3   | - Học lý thuyết về AWS: `Cloud Computing`, `Hạ tầng toàn cầu`, `Công cụ quản lý`, `Tối ưu chi phí`| 20/10/2026  | 20/10/2026     | [Cloud Computing là gì?](https://youtu.be/HxYZAK1coOI?si=F_xCS8fKtIYPKMlH) <br> [Hạ tầng AWS toàn cầu](https://youtu.be/pjr5a-HYAjI?si=eQrdfNleCuHz_DP8) <br> [Công cụ quản lý AWS](https://youtu.be/2PQYqH_HkXw?si=X6rUfZPPEVTVJeM0) <br> [Tối ưu chi phí AWS](https://youtu.be/IY61YlmXQe8?si=6XPJDVJQHpX6jORc) |
| 4   | Tìm hiều về bốn loại of ngân sách AWS: `Cost`, `Usage`, `RI` (Reservation Instance), `Saving Plan` <br> Làm lab về quản lý tài chính AWS | 21/10/2026   | 21/10/2026 |[Quản lý tài chính với AWS Budget](https://000007.awsfcaj.com/)|
| 5   | - Tìm hiểu về nguyên tắc cơ bản của AWS IAM: `User`, `User Group`, `Policy`, `Role` | 22/10/2026 | 22/10/2026    | [Quản lý truy cập với AWS Identity and Access Managment (IAM)](https://000002.awsfcaj.com) |
| 6   | - Làm lab về IAM:<br> <ul> <li> Tạo `Admin Group`, `Admin Role`, `Operator User`</li> <li>Tạo và đăng nhập `Admin User`</li> <li> Cấp quyền cho `Operator User` và chuyển đổi giữa `Admin User`</li> </ul> | 23/10/2026   | 23/10/2026      | [Tạo IAM Group và IAM User](https://000002.awsfcaj.com/2-create-admin-user-and-group/) <br> [Tạo IAM Role và IAM User](https://000002.awsfcaj.com/3-aws-role/) <br> [Chuyển đổi vai trò](https://000002.awsfcaj.com/4-switch-roles/)| |


### Kết quả đạt được tuần 1:
{{% notice warning %}} 
⚠️ **Note:** nhớ thêm
{{% /notice %}}

* Tạo thành công tài khoản AWS miễn phí
* Quen với bảng điều khiển của AWS
* Hiểu những lý thuyết cơ bản của AWS:

  * **Cloud**: On-demand distribution of IT resources via the Internet, with the model of pay-as-you-go.
  * **Global Infrastructure**: Servers distributed into geographic hierarchy
    * `Region`: A geographic area (e.g. `ap-southeast-2 – Sydney`), and each has at least three AZs
    * `Availability Zone (AZ)`: Contains one or more within that AZ
    * `Edge Location`: Provide AWS Services at lowest, possible latency (e.g `CDN CloudFront caching`)

### Ảnh chụp tuần 1
#### Những bài làm để nhận 100$
![Finished tasked to get $100](/images/1-Worklog/1.1-Week1/finished_tasks_to_get_100.png)

#### Các bài lab Billing and Budget
![Four Budget Types](/images/1-Worklog/1.1-Week1/budget_types.png)

#### Các bài lab IAM
![IAM Lab - Users](/images/1-Worklog/1.1-Week1/IAM_Lab-Users.png)

![IAM Lab - Roles](/images/1-Worklog/1.1-Week1/IAM_Lab-Roles.png)

![IAM Lab - Policy](/images/1-Worklog/1.1-Week1/IAM_Lab-Policy.png)

* Đăng nhập vào bảng điều khiển với tư cách `OperatorUser`:
![IAM Lab - Access as an operator](/images/1-Worklog/1.1-Week1/IAM_Lab-Operator_User.png)
### Mục tiêu tuần 2:
* Tìm hiểu và làm lab về AWS `Virtual Private Cloud (VPC)`
* Tìm hiểu và làm lab về AWS `Elastic Compute Cloud (EC2)`
