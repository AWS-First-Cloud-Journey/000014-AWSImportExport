---
title : "Import máy ảo lên AWS"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

#### Tổng quan 

Ở phần này, bạn sẽ sử dụng VM Import để import các máy ảo (VM) từ môi trường ảo hóa đang có của bạn (*có thể được deploy on-premise hoặc trên cloud*) thành một Amazon Machine Images (AMI) để rồi bạn có thể triển khai thành EC2 instance. 

**Nội dung**:
- [2.1. Export máy ảo từ On-premise](1-export-vm-from-virtual-env)
- [2.2. Tải máy ảo lên AWS](2-upload-vm-to-aws)
- [2.3. Import máy ảo vào AWS](3-import-vm-to-ami)
- [2.4. Triển khai Instance từ AMI](4-deploy-imported-vm)


{{% notice warning %}}
AWS khuyến cáo bạn nên import các máy ảo thành Amazon Machine Images (AMI) thay vì trực tiếp thành các instance.
{{% /notice %}}