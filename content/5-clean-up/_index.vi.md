+++
title = "Dọn dẹp tài nguyên"
date = 2021-06-22T09:29:03+07:00
weight = 5
chapter = false
pre = "<b>5. </b>"
+++

Ở phần này, bạn sẽ dọn dẹp tài nguyên trên AWS Cloud để tránh phát sinh chi phí.
1. Xóa EC2 Instance đã tạo trong bài lab
    - Truy cập **EC2 Management Console** 
    - Trên thanh điều hướng bên trái, chọn Intances
    - Chọn tất cả EC2 Instance liên quan tới bài lab.
    - Click Actions.
    - Click Manage Instance State.
    - Chọn Terminate.
    - Click Change State.
8. Xóa Security Group được tạo cùng với EC2 Instance
    - Truy cập **EC2 Management Console** 
    - Trên thanh điều hướng bên trái, chọn Security Groups
    - Chọn tất cả Security Groups liên quan tới bài lab.
    - Click Actions.
    - Click Delete security groups
    - Click Delete
2. Xóa AMI
    - Truy cập **EC2 Management Console** 
    - Trên thanh điều hướng bên trái, chọn AMIs
    - Chọn AMI liên quan tới bài lab.
    - Click Actions.
    - Click Deregister.
    - Click Continue.
3. Xóa S3 Bucket
    - Truy cập **S3 Management Console** 
    - Trên thanh điều hướng bên trái, chọn Buckets
    - Chọn Bucket liên quan tới bài lab và xóa hết tất cả nội dung. Hoặc, tick vào Bucket liên quan tới bài và chọn Empty
        ![5_EmptyBucket](../../../images/5/5_EmptyBucket.png?width=90pc)
    - Khi gặp prompt Empty Bucket, gõ *permanently delete* vào ô trống.
    - Chọn Exit.
    - Tick vào Bucket vừa được xóa nội dụng và chọn Delete.
    - Khi gặp prompt Delete bucket, gõ tên của Bucket muốn xóa vào ô trống.
    - Chọn Delete Bucket.
    - Lặp lại cho tới khi xóa hết các bucket liên quan tới bài.
4. Với IAM Role **vmimport**, bạn có thể giữ lại để sử dụng trong tương lai.