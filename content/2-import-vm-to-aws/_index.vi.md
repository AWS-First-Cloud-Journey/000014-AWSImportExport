---
title: "Import máy ảo vào AWS"
date: "`r Sys.Date()`"
weight: 2
chapter: false
pre: "<b>2. </b>"
---

#### Tổng quan

Trong phần này, chúng ta sẽ tìm hiểu cách sử dụng VM Import/Export để nhập các máy ảo (VM) từ môi trường ảo hóa hiện có (*có thể được triển khai on-premises hoặc trên cloud*) và chuyển đổi chúng thành Amazon Machine Images (AMIs), từ đó có thể khởi chạy như các Amazon EC2 instances.

#### Nội dung:
- [2.1. Export máy ảo từ môi trường on-premises](1-export-vm-from-virtual-env)
- [2.2. Upload máy ảo lên AWS](2-upload-vm-to-aws)  
- [2.3. Import máy ảo vào AWS](3-import-vm-to-ami)
- [2.4. Khởi chạy EC2 instance từ AMI đã import](4-deploy-imported-vm)

> :warning: **Lưu ý: AWS khuyến nghị bạn nên import các máy ảo vào Amazon Machine Images (AMIs) thay vì trực tiếp tạo các EC2 instances.**