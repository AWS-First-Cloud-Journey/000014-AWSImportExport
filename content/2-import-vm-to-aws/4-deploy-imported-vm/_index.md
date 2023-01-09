---
title : "Deploy Instance from AMI"
date : "`r Sys.Date()`"
weight : 4
chapter : false
pre : " <b> 2.4 </b> "
---


#### Initialize EC2 machine from AMI

To deploy the virtual machine from the imported AMI, we perform the following steps:

1. To deploy the virtual machine from the imported AMI, we perform the following steps:

   - Access to EC2 Management console.
   - In the navigation bar, select AMIs.
   - Select the AMI you just imported from the virtual machine (eg import-ami-08a9efac866dfcb04). Then select Launch.

![ VMWare Workstation](/images/6/0001.png?featherlight=false&width=90pc)

2. **Name**, enter **Import-Server**

![ VMWare Workstation](/images/6/0002.png?featherlight=false&width=90pc)

3. Keep the default AMI.

![ VMWare Workstation](/images/6/0003.png?featherlight=false&width=90pc)

4. Keep **Instance type** and select **Create new key pair**

![ VMWare Workstation](/images/6/0004.png?featherlight=false&width=90pc)

5. Fill in the key pair information and select **Create key pair**

![ VMWare Workstation](/images/6/0005.png?featherlight=false&width=90pc)

6. Leave the default **Network settings**

![ VMWare Workstation](/images/6/0006.png?featherlight=false&width=90pc)

7. Select **View all instances**

![ VMWare Workstation](/images/6/0007.png?featherlight=false&width=90pc)

8. Check the created instance.

![ VMWare Workstation](/images/6/0008.png?featherlight=false&width=90pc)

9. Do SSH into the instance.

![ VMWare Workstation](/images/6/0009.png?featherlight=false&width=90pc)

10. Select **SSH**

![ VMWare Workstation](/images/6/00010.png?featherlight=false&width=90pc)

11. Complete SSH credentials.

![ VMWare Workstation](/images/6/00011.png?featherlight=false&width=90pc)

12. Enter the password.

![ VMWare Workstation](/images/6/00012.png?featherlight=false&width=90pc)

13. Complete SSH.

![ VMWare Workstation](/images/6/00013.png?featherlight=false&width=90pc)

14. Test ping test.

![ VMWare Workstation](/images/6/00014.png?featherlight=false&width=90pc)