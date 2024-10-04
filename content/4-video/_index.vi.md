+++
title = "Video tham khảo"
date = 2020
weight = 4
chapter = false
pre = "<b>4. </b>"
+++

[Import/Export Lab](https://www.youtube.com/playlist?list=PL1_LRceP1u5iQ32zwbFtEE8oZFVeXfX07 "Import/Export Lab")

### Giới hạn

Việc xuất các EC2 instance và EBS volume phải tuân theo các giới hạn sau:

- Bạn phải xuất các instance và volume của mình sang một trong các định dạng image sau mà môi trường ảo hóa của bạn hỗ trợ:
  - Open Virtual Appliance (OVA), tương thích với VMware vSphere version 4, 5 và 6.
  - Virtual Hard Disk (VHD), tương thích với Citrix Xen và Microsoft Hyper-V.
  - VMware ESX Virtual Machine Disk (VMDK) được tối ưu hóa theo luồng, tương thích với VMware ESX và VMware vSphere version 4, 5 và 6.

- Không thể xuất instance chứa phần mềm của bên thứ ba do AWS cung cấp. Ví dụ: VM Export không thể xuất các instance Windows hoặc SQL Server hoặc bất kỳ instance nào được tạo từ AMI trong AWS Marketplace.

- Không thể xuất instance có encrypted EBS snapshot trong block device mapping.

- Không thể xuất instance có instance store volume trong block device mapping.

- Chỉ có thể xuất EBS volume được chỉ định trong block device mapping, không phải EBS volume được attach sau khi launch instance.

- Không thể xuất instance được launch từ imported image nếu đã xóa AMI snapshot hoặc EBS snapshot cho AMI đó. Để khắc phục, hãy tạo AMI từ instance và xuất AMI.

- Không thể xuất instance có nhiều virtual disk.

- Không thể xuất instance có nhiều network interface.

- Không thể xuất instance từ Amazon EC2 nếu đã share instance đó từ tài khoản AWS khác.

- Mặc định, không thể thực hiện quá 5 concurrent conversion task cho mỗi Region. Giới hạn này có thể tăng lên tối đa 20.

- Không hỗ trợ VM có dung lượng lớn hơn 1 TiB.

- Có thể xuất volume sang S3 bucket không mã hóa hoặc bucket được mã hóa bằng SSE-S3. Không thể xuất sang S3 bucket được mã hóa bằng SSE-KMS.