+++
title = "Video tham khảo"
date = 2020
weight = 4
chapter = false
pre = "<b>4. </b>"
+++

Link video tham khảo :
[Import/Export Lab](https://www.youtube.com/playlist?list=PL1_LRceP1u5iQ32zwbFtEE8oZFVeXfX07 "Import/Export Lab")

#### Giới hạn 

Việc xuất các phiên bản và khối lượng phải tuân theo các giới hạn sau:

- Bạn phải xuất các phiên bản và ổ đĩa của mình sang một trong các định dạng hình ảnh sau mà môi trường ảo hóa của bạn hỗ trợ:

  - Open Virtual Appliance (OVA), tương thích với VMware vSphere phiên bản 4, 5 và 6.

  - Đĩa cứng ảo (VHD), tương thích với các sản phẩm ảo hóa Citrix Xen và Microsoft Hyper-V.

  - Đĩa máy ảo ESX (VMDK) được tối ưu hóa theo luồng, tương thích với VMware ESX và VMware vSphere phiên bản 4, 5 và 6.

- Bạn không thể xuất phiên bản nếu phiên bản đó chứa phần mềm của bên thứ ba do AWS cung cấp. Ví dụ: VM Export không thể xuất các phiên bản Windows hoặc SQL Server hoặc bất kỳ phiên bản nào được tạo từ một hình ảnh trong AWS Marketplace.

- Bạn không thể xuất phiên bản có ảnh chụp nhanh EBS được mã hóa trong ánh xạ thiết bị khối.

- Bạn không thể xuất phiên bản có khối lượng lưu trữ phiên bản trong ánh xạ thiết bị khối.

- Bạn chỉ có thể xuất ổ đĩa EBS được chỉ định trong ánh xạ thiết bị khối, không phải ổ đĩa EBS được đính kèm sau khi khởi chạy phiên bản.

- Bạn không thể xuất phiên bản được khởi chạy từ hình ảnh đã nhập nếu bạn đã xóa ảnh chụp nhanh AMI hoặc EBS cho AMI. Để khắc phục sự cố, hãy tạo AMI từ phiên bản và xuất AMI.

- Bạn không thể xuất một phiên bản có nhiều đĩa ảo.

- Bạn không thể xuất một phiên bản có nhiều giao diện mạng.

- Bạn không thể xuất phiên bản từ Amazon EC2 nếu bạn đã chia sẻ phiên bản đó từ một tài khoản AWS khác.

- Theo mặc định, bạn không thể tiến hành nhiều hơn 5 tác vụ chuyển đổi cho mỗi Khu vực cùng một lúc. Giới hạn này có thể điều chỉnh lên đến 20.

- Máy ảo có dung lượng lớn hơn 1 TiB không được hỗ trợ.

- Bạn có thể xuất một ổ đĩa sang bộ chứa S3 không được mã hóa hoặc sang bộ chứa được mã hóa bằng SSE-S3. Bạn không thể xuất sang bộ chứa S3 được mã hóa bằng SSE-KMS.