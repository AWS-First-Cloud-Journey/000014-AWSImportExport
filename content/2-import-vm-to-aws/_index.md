---
title : "Import virtual machine to AWS"
date : "`r Sys.Date()`"
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

#### Overview

In this section, you'll use VM Import to import virtual machines (VMs) from your existing virtualization environment (*can be deployed on-premise or in the cloud*) into an Amazon Machine Images (AMI) for then you can deploy to EC2 instance.

**Content**:
- [2.1. Export virtual machine from On-premise](1-export-vm-from-virtual-env)
- [2.2. Upload VMs to AWS](2-upload-vm-to-aws)
- [2.3. Import virtual machines into AWS](3-import-vm-to-ami)
- [2.4. Deploy Instance from AMI](4-deploy-imported-vm)


{{% notice warning %}}
AWS recommends that you import virtual machines into Amazon Machine Images (AMI) instead of directly into instances.
{{% /notice %}}