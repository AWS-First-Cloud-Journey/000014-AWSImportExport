---
title: "Triển khai EC2 Instance từ AMI"
date: "`r Sys.Date()`"
weight: 4
chapter: false
pre: "<b> 2.4 </b>"
---

#### Triển khai EC2 Instance từ AMI

Dưới đây là hướng dẫn chi tiết để triển khai EC2 instance từ AMI vừa được import:

1. Truy cập vào **Amazon EC2 console**.

2. Trong navigation pane, chọn mục **AMIs**.

3. Tìm và chọn AMI bạn vừa import (ví dụ: `import-ami-08a9efac866dfcb04`) và click nút **Launch instance from AMI**.

   ![EC2 Console](/images/6/0001.png?featherlight=false&width=90pc)

4. **Name**: Nhập tên cho EC2 instance, ví dụ: **Import-Server**.

   ![Instance Name](/images/6/0002.png?featherlight=false&width=90pc)

5. **AMI**: Giữ nguyên AMI mặc định đã chọn.

   ![AMI Selection](/images/6/0003.png?featherlight=false&width=90pc)

6. **Instance type**: Giữ nguyên instance type đã chọn và click **Create new key pair**.

   ![Instance Type](/images/6/0004.png?featherlight=false&width=90pc)

7. **Key pair name**: Nhập tên cho key pair và click **Create key pair**.

   ![Key Pair](/images/6/0005.png?featherlight=false&width=90pc)

8. **Network settings**: Giữ nguyên cấu hình mạng mặc định.

   ![Network Settings](/images/6/0006.png?featherlight=false&width=90pc)

9. Click **View all instances**.

   ![View Instances](/images/6/0007.png?featherlight=false&width=90pc)

10. Xác nhận thông tin instance vừa tạo.

    ![Instance Details](/images/6/0008.png?featherlight=false&width=90pc)

11. Thực hiện SSH connection tới instance.

    ![SSH Connection](/images/6/0009.png?featherlight=false&width=90pc)

12. Chọn **SSH client** để lấy thông tin kết nối.

    ![SSH Client](/images/6/00010.png?featherlight=false&width=90pc)

13. Hoàn tất nhập thông tin SSH connection.

    ![SSH Info](/images/6/00011.png?featherlight=false&width=90pc)

14. Nhập password để hoàn tất SSH authentication.

    ![SSH Authentication](/images/6/00012.png?featherlight=false&width=90pc)

15. Sau khi SSH connection thành công, bạn đã triển khai xong EC2 instance từ AMI và có thể kiểm tra connectivity bằng lệnh ping.

    ![Connectivity Check](/images/6/00014.png?featherlight=false&width=90pc)