---
title : "Export instance from AWS"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

#### Overview

In this section, you will practice exporting virtual machines from an EC2 Instance and from an AMI. We will utilize an S3 bucket to store virtual machine files exported from AWS Instances or AMIs.

Exporting is highly beneficial when you aim to deploy a duplicate of your EC2 instance within a virtualized environment on your on-premise system. You can export the majority of instances to various environments such as Citrix Xen, Microsoft Hyper-V, or VMware vSphere.

> ℹ️ **Note:** If you are utilizing VMWare vSphere, there's an alternative method available. You can use the AWS Connector for vCenter to export EC2 instances.

#### Content

- [3.1 Setting up S3 bucket ACL](1-config-s3-for-exporting)
- [3.2 Exporting a virtual machine from an Instance](2-export-from-instance)
- [3.3 Exporting a virtual machine from an AMI](3-export-from-ami)
