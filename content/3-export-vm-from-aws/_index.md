+++
title = "Export instance from AWS"
date = 2020
weight = 3
chapter = false
pre = "<b>3. </b>"
+++

Việc export hữu ích khi bạn muốn triển khai một bản sao của EC2 instance ở hệ thống on-premise của mình trên môi trường ảo hóa. Bạn có thể export hầu hết các instance cho các môi trường như Citrix Xen, Microsoft Hyper-V hay VMware vSphere.

{{% notice note %}}
Nếu bạn sử dụng VMWare vSphere, bạn có thể sử dụng một phương thức khác là AWS Connector cho vCenter để export EC2 instance.
{{% /notice %}}

Chúng ta sẽ sử dụng S3 bucket để lưu trữ tập tin máy ảo được export ra từ AWS Instance hoặc AMI.