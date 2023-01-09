---
title : "Export instance từ AWS"
date :  "`r Sys.Date()`" 
weight : 3 
chapter : false
pre : " <b> 3. </b> "
---

#### Tổng quan

Ở phần này, bạn sẽ thực hành export máy ảo từ EC2 Instance và từ AMI. Chúng ta sẽ sử dụng S3 bucket để lưu trữ tập tin máy ảo được export ra từ AWS Instance hoặc AMI.

Việc export rất hữu ích khi bạn muốn triển khai một bản sao của EC2 instance trên môi trường ảo hóa ở hệ thống on-premise của mình. Bạn có thể export hầu hết các instance cho các môi trường như Citrix Xen, Microsoft Hyper-V hay VMware vSphere.

{{% notice note %}}
Nếu bạn sử dụng VMWare vSphere, bạn có thể sử dụng một phương thức khác là AWS Connector cho vCenter để export EC2 instance.
{{% /notice %}}

**Nội dung**:
- [3.1 Thiết lập S3 bucket ACL](1-config-s3-for-exporting)
- [3.2 Export máy ảo từ Instance](2-export-from-instance)
- [3.3 Export máy ảo từ AMI](3-export-from-ami)