---
title : "AWS Import/Export"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
---

# Virtual Machine (VM) Import/Export

#### Tổng quan

Trong bài lab này, bạn sẽ được thực hành về VM Import/Export, một bài tập được xây dựng dựa trên kiến thức từ các bài lab trước. Để hoàn thành bài lab này, bạn cần cài đặt sẵn **AWS CLI** và một môi trường ảo hóa (**VMWare Workstation**) trên máy tính của bạn.

#### VM Import/Export

**VM Import/Export** là một dịch vụ cho phép bạn import các máy ảo (VM) từ môi trường ảo hóa của bạn sang Amazon EC2 và ngược lại. Tính năng này cho phép bạn chuyển dịch các ứng dụng cũng như tài nguyên hạ tầng từ môi trường ảo hóa on-premises sang Amazon EC2, sao lưu máy ảo của bạn sang EC2, tạo một kho lưu trữ các máy ảo để dự phòng và phục hồi sau sự cố.

Bạn có thể sử dụng VM Import/Export mà không bị thu chi phí dịch vụ (trừ chi phí cho các máy ảo EC2 và lưu trữ trên **S3 Bucket**).

#### AWS Simple Storage Service (S3) 

**AWS S3** là một dịch vụ lưu trữ dữ liệu cỡ lớn, với một **S3 bucket** chứa đựng nhiều **Object**. Bạn có thể lưu trữ một object với kích cỡ lên tới 5TB và không bị giới hạn về số lượng object lưu trữ trong một bucket.

