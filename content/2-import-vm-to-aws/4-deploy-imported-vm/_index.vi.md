---
title: "Triển khai EC2 Instance từ AMI"
date: "2025-10-23"
weight: 4
chapter: false
pre: "<b> 2.4 </b>"
---

#### Triển khai EC2 Instance từ AMI

Dưới đây là hướng dẫn chi tiết để triển khai EC2 instance từ AMI vừa được import:

1. Truy cập vào **Amazon EC2 console**.

2. Trong navigation pane, chọn mục **AMIs**.
![EC2 Console](/images/6/1.png?featherlight=false&width=90pc)

3. Tìm và chọn AMI bạn vừa import (ví dụ: `ami-0f0f06b6fef407b6f`) và click nút **Launch instance from AMI**.

   ![EC2 Console](/images/6/2.png?featherlight=false&width=90pc)

4. **Name**: Nhập tên cho EC2 instance, ví dụ:**```Import-Server```**.

   ![Instance Name](/images/6/3.png?featherlight=false&width=90pc)

5. **AMI**: Giữ nguyên AMI mặc định đã chọn.

   ![AMI Selection](/images/6/4.png?featherlight=false&width=90pc)
   

6. **Instance type**: Giữ nguyên instance type đã chọn và click **Create new key pair**.

   ![Instance Type](/images/6/5.png?featherlight=false&width=90pc)

7. **Key pair name**: Nhập tên cho key pair ví dụ `import-server-key` và click **Create key pair**.

   ![Key Pair](/images/6/6.png?featherlight=false&width=90pc)

8. **Network settings**: Giữ nguyên cấu hình mạng mặc định.

   ![Network Settings](/images/6/7.png?featherlight=false&width=90pc)

9. Click **Launch instance**.

   ![View Instances](/images/6/8.png?featherlight=false&width=90pc)

10. Xác nhận thông tin instance vừa tạo.

    ![Instance Details](/images/6/9.png?featherlight=false&width=90pc)
    ![SSH Connection](/images/6/10.png?featherlight=false&width=90pc)

11. Thực hiện SSH connection tới instance.
    ![SSH Connection](/images/6/11.png?featherlight=false&width=90pc)
    

12. Chọn **SSH client** để lấy thông tin kết nối.

    ![SSH Client](/images/6/12.png?featherlight=false&width=90pc)

13. Hoàn tất nhập thông tin SSH connection.

    ![SSH Info](/images/6/13.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/14.png?featherlight=false&width=90pc)
    

14. Nhập password để hoàn tất SSH authentication.

    
    ![SSH Info](/images/6/15.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/16.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/17.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/18.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/19.png?featherlight=false&width=90pc)

15. Sau khi SSH connection thành công, bạn đã triển khai xong EC2 instance từ AMI và có thể kiểm tra connectivity bằng lệnh ping ví dụ ```ping amazon.com -c5```

    ![Connectivity Check](/images/6/20.png?featherlight=false&width=90pc)