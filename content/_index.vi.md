---
title: "AWS VM Import/Export"
date: "`r Sys.Date()`"
weight: 1
chapter: false
---

# VM Import/Export

## Tổng quan

Trong bài lab này, bạn sẽ thực hành về VM Import/Export, một bài tập được xây dựng dựa trên kiến thức từ các bài lab trước. Để hoàn thành bài lab này, bạn cần cài đặt sẵn **AWS CLI** và một môi trường ảo hóa (như **VMware Workstation**) trên máy tính của bạn.

## VM Import/Export

**VM Import/Export** là một dịch vụ cho phép bạn import các máy ảo (VM) từ môi trường ảo hóa của bạn vào Amazon EC2 và ngược lại. Tính năng này cho phép bạn:

- Chuyển dịch các ứng dụng và tài nguyên hạ tầng từ môi trường ảo hóa on-premises sang Amazon EC2
- Sao lưu máy ảo của bạn vào EC2
- Tạo một kho lưu trữ các máy ảo để dự phòng và phục hồi sau sự cố

Bạn có thể sử dụng VM Import/Export mà không bị thu phí dịch vụ (ngoại trừ chi phí cho các instance EC2 và lưu trữ trên S3 bucket).

## Amazon Simple Storage Service (Amazon S3)

**Amazon S3** là một dịch vụ lưu trữ đối tượng với khả năng mở rộng cao. Một **S3 bucket** có thể chứa nhiều **object**. Bạn có thể lưu trữ một object với kích thước lên tới 5TB và không bị giới hạn về số lượng object lưu trữ trong một bucket.