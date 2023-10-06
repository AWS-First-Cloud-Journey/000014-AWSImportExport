---
title : "Import máy ảo lên AWS"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

#### Tổng quan

Trong phần này, chúng ta sẽ tìm hiểu cách sử dụng VM Import để nhập các máy ảo (VM) từ môi trường ảo hóa hiện có (*có thể được triển khai on-premise hoặc trên cloud*) và chuyển chúng thành Amazon Machine Images (AMI), từ đó có thể triển khai như các EC2 instance.

#### Nội dung:
- [2.1. Xuất máy ảo từ On-premise](1-export-vm-from-virtual-env)
- [2.2. Tải máy ảo lên AWS](2-upload-vm-to-aws)
- [2.3. Nhập máy ảo vào AWS](3-import-vm-to-ami)
- [2.4. Triển khai Instance từ AMI](4-deploy-imported-vm)

> :warning: **Lưu ý: AWS đề xuất bạn nên nhập các máy ảo vào Amazon Machine Images (AMI) thay vì trực tiếp tạo các instance.**
