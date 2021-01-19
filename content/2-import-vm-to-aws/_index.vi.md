+++
title = "Import máy ảo lên AWS"
date = 2020
weight = 2
chapter = false
pre = "<b>2. </b>"
+++

Bạn có thể sử dụng VM Import để import các máy ảo (VM) từ môi trường ảo hóa đang có của bạn (có thể được deploy on-premise hoặc trên cloud) thành một EC2 instance thông qua việc tạo Amazon Machine Images (AMI) để bạn có thể triển khai thành instance.

{{% notice warning %}}
AWS khuyến cáo bạn nên import các máy ảo thành Amazon Machine Images (AMI) thay vì trực tiếp thành các instance.
{{% /notice %}}