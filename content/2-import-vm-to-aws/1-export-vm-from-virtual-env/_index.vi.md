+++
title = "Export máy ảo từ On-premise"
date = 2020
weight = 1
chapter = false
pre = "<b>2.1. </b>"
+++

Ở bước này, chúng ta sẽ tiến hành export máy ảo để sử dụng cho việc chuyển đổi lên nền tảng AWS.

**Nội dung:**
- [Export máy ảo từ Hyper-V](#export-máy-ảo-từ-hyper-v)
- [Export máy ảo từ VMWare Workstation](#export-máy-ảo-từ-vmware-workstation)


{{% notice note %}}
Lưu ý, trước khi tiến hành export máy ảo, hãy đảm bảo rằng các máy ảo này đều đã được Shutdown.
{{% /notice %}}

#### Export máy ảo từ Hyper-V

1. Chuột phải vào máy ảo đã được khởi tạo trên Hyper-V, chọn **Export**.
![Export](../../../images/2/1.png?width=90pc)
2. Lựa chọn vị trí để export máy ảo.
![Export](../../../images/2/2.png?width=90pc)
3. Truy xuất vào vị trí export máy ảo, tập tin chúng ta sử dụng sẽ là tập tin **VHDX** (<Tên Máy ảo>.vhdx) ở trong thư mục **Virtual Hard Disks**.
![Export](../../../images/2/3.png?width=90pc)

#### Export máy ảo từ VMWare Workstation

1. Truy cập VMWare Workstation, chọn máy ảo vừa được khởi tạo, chọn **File**, và chọn **Export to OVF...**
![Export](../../../images/2/4.png?width=90pc)
2. Chọn vị trí lưu file export
![Export](../../../images/2/5.png?width=90pc)
3. Truy xuất vào vị trí export máy ảo, tập tin chúng ta sử dụng sẽ là tập tin **.vmdk**
![Export](../../../images/2/6.png?width=90pc)
