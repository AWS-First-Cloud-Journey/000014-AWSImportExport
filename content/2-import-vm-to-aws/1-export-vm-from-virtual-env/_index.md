---
title : "Export virtual machine from On-premise"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 2.1 </b> "
---


## Exporting Virtual Machine for AWS Migration

Follow these steps to export the virtual machine for migration to the AWS platform:

1. Open **VMWare Workstation** and select the newly created virtual machine.

2. Click on the **File** menu, and then choose **Export to OVF…**

   ![VMWare Workstation](/images/3/0003.png?featherlight=false&width=90pc)

3. Select the location where you want to save the export file.

   ![VMWare Workstation](/images/3/0004.png?featherlight=false&width=90pc)

4. Wait for approximately 5 minutes while the export process completes.

   ![VMWare Workstation](/images/3/0005.png?featherlight=false&width=90pc)

5. Once the export is done, access the location where the virtual machine was exported. Look for the **.vmdk** file, which will be used in the migration process.

   ![VMWare Workstation](/images/3/0006.png?featherlight=false&width=90pc)
