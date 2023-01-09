---
title : "Preparing the virtual machine"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 1. </b> "
---

#### Overview

In this step, you will perform the initialization of a virtual machine on your on-prem virtualization environment. The virtual machine that will be initialized is **Ubuntu Desktop**.
 
As part of the exercise, you will deploy virtual machines in a virtualized environment **VMWare Workstation** on-premise.

#### Prepare virtual machine in virtualized environment VMWare Workstation

{{% notice note %}}
To do this step, you need to install **VMWare Workstation Pro**. Although the app is paid, you will be allowed to use it for free for the first 30 days.
{{% /notice %}}

1. Install VMWare Workstation Pro at [Download WMWare Workstation Pro](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html).

2. Download OS [Ubuntu](https://ubuntu.com/download/desktop)


3. Access VMWare Workstation, select **Create a New Virtual Machine**

![ VMWare Workstation](/images/2/0001.png?featherlight=false&width=90pc)

4. At **Welcome to the New Virtual Machine WWizard**, select **Typical (recommended)**

![ VMWare Workstation](/images/2/0002.png?featherlight=false&width=90pc)

5. In **Guest Operating System Insstallation**, select **Image file (.iso)** of the latest Ubuntu desktop version. You can download this file from the [Ubuntu Release] page (https://ubuntu.com/download/desktop)

![ VMWare Workstation](/images/2/0003.png?featherlight=false&width=90pc)

6. At **Easy Install Innformation** enter **Username** as **awsstudent** and enter **password**.

![ VMWare Workstation](/images/2/0004.png?featherlight=false&width=90pc)

7. At **Name the Virtual MMachine** name the virtual machine **Ubuntu**

![ VMWare Workstation](/images/2/0005.png?featherlight=false&width=90pc)

8. At **Specify Disk CCacity** enter **20GB**

![ VMWare Workstation](/images/2/0006.png?featherlight=false&width=90pc)

9. Review the parameters and select Finish to proceed with the installation.

![ VMWare Workstation](/images/2/0007.png?featherlight=false&width=90pc)

10. Complete the **Ubuntu** installation in VMware.

![ VMWare Workstation](/images/2/0008.png?featherlight=false&width=90pc)

11. User configuration.

![ VMWare Workstation](/images/2/0009.png?featherlight=false&width=90pc)

12. After the installation and configuration process is complete, you install OpenSSH Server to connect SSH to this virtual machine with the following commands:

```
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```

![ VMWare Workstation](/images/2/00010.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/2/00011.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/2/00012.png?featherlight=false&width=90pc)