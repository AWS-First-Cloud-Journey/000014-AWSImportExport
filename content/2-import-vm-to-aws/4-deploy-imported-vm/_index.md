---
title: "Deploy Instance from AMI"
date: "2025-10-23"
weight: 4
chapter: false
pre: "<b> 2.4 </b>"
---

#### Deploy EC2 Instance from AMI

Below is a detailed guide to deploy an EC2 instance from the newly imported AMI:

1. Access the **Amazon EC2 console**.

2. In the navigation pane, select **AMIs**.
![EC2 Console](/images/6/1.png?featherlight=false&width=90pc)

3. Find and select the AMI you just imported (e.g., `ami-0f0f06b6fef407b6f`) and click **Launch instance from AMI**.

   ![EC2 Console](/images/6/2.png?featherlight=false&width=90pc)

4. **Name**: Enter a name for the EC2 instance, for example: **```Import-Server```**.

   ![Instance Name](/images/6/3.png?featherlight=false&width=90pc)

5. **AMI**: Keep the default selected AMI.

   ![AMI Selection](/images/6/4.png?featherlight=false&width=90pc)
   

6. **Instance type**: Keep the default selected instance type and click **Create new key pair**.

   ![Instance Type](/images/6/5.png?featherlight=false&width=90pc)

7. **Key pair name**: Enter a name for the key pair, for example `import-server-key` and click **Create key pair**.

   ![Key Pair](/images/6/6.png?featherlight=false&width=90pc)

8. **Network settings**: Keep the default network configuration.

   ![Network Settings](/images/6/7.png?featherlight=false&width=90pc)

9. Click **Launch instance**.

   ![View Instances](/images/6/8.png?featherlight=false&width=90pc)

10. Confirm the information of the newly created instance.

    ![Instance Details](/images/6/9.png?featherlight=false&width=90pc)
    ![SSH Connection](/images/6/10.png?featherlight=false&width=90pc)

11. Perform SSH connection to the instance.
    ![SSH Connection](/images/6/11.png?featherlight=false&width=90pc)
    

12. Select **SSH client** to get connection information.

    ![SSH Client](/images/6/12.png?featherlight=false&width=90pc)

13. Complete entering SSH connection information.

    ![SSH Info](/images/6/13.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/14.png?featherlight=false&width=90pc)
    

14. Enter password to complete SSH authentication.

    
    ![SSH Info](/images/6/15.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/16.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/17.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/18.png?featherlight=false&width=90pc)
    ![SSH Info](/images/6/19.png?featherlight=false&width=90pc)

15. After successful SSH connection, you have completed deploying the EC2 instance from AMI and can check connectivity using ping command, for example ```ping amazon.com -c5```

    ![Connectivity Check](/images/6/20.png?featherlight=false&width=90pc)
