---
title : "Export instance from AWS"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

#### Overview

In this section, you will practice exporting virtual machines from EC2 Instance and from AMI. We will use S3 bucket to store virtual machine files exported from AWS Instance or AMI.

Exporting is useful when you want to deploy a copy of your EC2 instance on a virtualized environment on your on-premise system. You can export most instances to environments such as Citrix Xen, Microsoft Hyper-V or VMware vSphere.

{{% notice note %}}
If you use VMWare vSphere, you can use another method, AWS Connector for vCenter, to export EC2 instances.
{{% /notice %}}

**Content**:
- [3.1 Setting up S3 bucket ACL](1-config-s3-for-exporting)
- [3.2 Export virtual machine from Instance](2-export-from-instance)
- [3.3 Export virtual machine from AMI](3-export-from-ami)