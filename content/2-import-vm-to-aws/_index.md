---
title : "Import virtual machine to AWS"
date : "`r Sys.Date()`"
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

#### Overview

In this section, you'll learn how to use VM Import to bring virtual machines (VMs) from your current virtualization environment (whether deployed on-premise or in the cloud) into an Amazon Machine Image (AMI). This will allow you to later deploy them onto EC2 instances.

**Content**:
- [2.1. Exporting VM from On-premise](#1-export-vm-from-virtual-env)
- [2.2. Uploading VMs to AWS](#2-upload-vm-to-aws)
- [2.3. Importing Virtual Machines into AWS](#3-import-vm-to-ami)
- [2.4. Deploying an Instance from AMI](#4-deploy-imported-vm)

> :warning: **Note**: AWS strongly recommends importing virtual machines into Amazon Machine Images (AMI) rather than directly into instances.
