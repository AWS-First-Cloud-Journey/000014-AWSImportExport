---
title : "Export instance từ AWS"
date :  "`r Sys.Date()`" 
weight : 3 
chapter : false
pre : " <b> 3. </b> "
---

#### Tổng quan

Trong phần này, chúng ta sẽ thực hiện việc xuất máy ảo từ EC2 Instance và từ AMI, với việc sử dụng định dạng Markdown để trình bày. Quá trình này cũng bao gồm việc sử dụng S3 bucket để lưu trữ các tệp máy ảo sau khi đã xuất từ AWS Instance hoặc AMI.

Việc xuất này mang lại rất nhiều lợi ích, đặc biệt khi bạn cần triển khai một bản sao của EC2 instance trên môi trường ảo hóa tại hệ thống on-premise của bạn. Bạn có thể thực hiện việc xuất này cho hầu hết các instance và áp dụng cho các môi trường như Citrix Xen, Microsoft Hyper-V hoặc VMware vSphere.

> Nếu bạn đang sử dụng VMWare vSphere, có một phương pháp khác mà bạn có thể áp dụng, đó là sử dụng AWS Connector cho vCenter để xuất EC2 instance.

**Nội dung**:
- [3.1 Thiết lập ACL cho S3 bucket](1-config-s3-for-exporting)
- [3.2 Xuất máy ảo từ Instance](2-export-from-instance)
- [3.3 Xuất máy ảo từ AMI](3-export-from-ami)
