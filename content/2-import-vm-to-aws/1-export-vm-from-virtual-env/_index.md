---
title: "Export Virtual Machine from On-premises"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 2.1 </b> "
---

## Exporting Virtual Machine for AWS Migration

Follow these steps to export the virtual machine for migration to the AWS Cloud:

1. Open **VMware Workstation** and select the newly created virtual machine.

2. Click on the **File** menu, and then choose **Export to OVF...**

   ![VMware Workstation](/images/3/0003.png?featherlight=false&width=90pc)

3. Select the destination for the export file.

   ![VMware Workstation](/images/3/0004.png?featherlight=false&width=90pc)

4. Wait approximately 5 minutes for the export process to complete.

   ![VMware Workstation](/images/3/0005.png?featherlight=false&width=90pc)

5. Once the export is complete, navigate to the export location. Locate the **.vmdk** file, which will be used in the AWS migration process.

   ![VMware Workstation](/images/3/0006.png?featherlight=false&width=90pc)