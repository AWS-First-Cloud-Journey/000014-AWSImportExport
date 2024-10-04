---
title: "Export EC2 Instance từ AWS"
date: "`r Sys.Date()`"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

#### Tổng quan

Trong phần này, chúng ta sẽ thực hiện việc export EC2 Instance và AMI, sử dụng định dạng Markdown để trình bày. Quy trình này cũng bao gồm việc sử dụng S3 bucket để lưu trữ các file image sau khi đã exported từ EC2 Instance hoặc AMI.

Việc export này mang lại nhiều lợi ích, đặc biệt khi bạn cần triển khai một bản sao của EC2 instance trên môi trường ảo hóa tại hệ thống on-premises. Bạn có thể thực hiện export này cho hầu hết các instance và áp dụng cho các nền tảng ảo hóa như Citrix Xen, Microsoft Hyper-V hoặc VMware vSphere.

> Nếu bạn đang sử dụng VMware vSphere, có một phương pháp thay thế là sử dụng AWS Connector for vCenter để export EC2 instance.

**Nội dung**:
- [3.1 Cấu hình ACL cho S3 bucket](1-config-s3-for-exporting)  
- [3.2 Export máy ảo từ EC2 Instance](2-export-from-instance)
- [3.3 Export máy ảo từ AMI](3-export-from-ami)