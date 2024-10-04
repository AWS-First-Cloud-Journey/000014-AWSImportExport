+++
title = "Dọn dẹp tài nguyên"
date = 2021-06-22T09:29:03+07:00
weight = 5
chapter = false
pre = "<b>5. </b>"
+++

Ở phần này, bạn sẽ dọn dẹp tài nguyên trên AWS Cloud để tránh phát sinh chi phí.

1. Xóa EC2 Instance đã tạo trong bài lab
    - Truy cập **EC2 console**
    - Trong navigation pane, chọn **Instances**
    - Chọn tất cả EC2 Instance liên quan tới bài lab
    - Chọn **Actions** > **Instance state** > **Terminate**
    - Xác nhận bằng cách chọn **Terminate**

2. Xóa Security Group được tạo cùng với EC2 Instance
    - Trong EC2 console, chọn **Security Groups** từ navigation pane
    - Chọn tất cả Security Group liên quan tới bài lab
    - Chọn **Actions** > **Delete security groups**
    - Xác nhận bằng cách chọn **Delete**

3. Xóa AMI
    - Trong EC2 console, chọn **AMIs** từ navigation pane
    - Chọn AMI liên quan tới bài lab
    - Chọn **Actions** > **Deregister AMI**
    - Xác nhận bằng cách chọn **Continue**

4. Xóa S3 Bucket
    - Truy cập **S3 console**
    - Chọn bucket liên quan tới bài lab
    - Chọn **Empty** để xóa tất cả objects trong bucket
    - Nhập "permanently delete" để xác nhận
    - Sau khi bucket trống, chọn **Delete**
    - Nhập tên bucket để xác nhận việc xóa
    - Lặp lại cho tất cả buckets liên quan tới bài lab

5. Đối với IAM Role **vmimport**, bạn có thể giữ lại để sử dụng trong tương lai.