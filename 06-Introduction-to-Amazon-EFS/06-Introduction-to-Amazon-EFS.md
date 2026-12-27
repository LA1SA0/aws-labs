
# Introduction to Amazon Elastic File System (EFS)

Hands-on lab completed through **AWS Skill Builder**.

## Overview

This lab explores Amazon Elastic File System (Amazon EFS), a fully managed, scalable file storage service that can be accessed by multiple Amazon EC2 instances.

The activities covered creating an EFS file system, configuring network access, mounting the file system on a Linux EC2 instance, and examining storage performance using FIO and Amazon CloudWatch.

## Objectives

- Configure a security group for EFS network access.
- Create an Amazon EFS file system and mount targets.
- Connect to a Linux EC2 instance using AWS Systems Manager Session Manager.
- Install Amazon EFS utilities and mount the file system.
- Run a storage performance benchmark using FIO.
- Monitor EFS performance metrics with Amazon CloudWatch.

## 1. Configuring the EFS Security Group

The first task involved creating a security group to control network traffic between the EC2 instance and the EFS mount targets.

The security group was configured with the following settings:

| Configuration | Value |
|---|---|
| Security group name | EFS Mount Target |
| Description | Inbound NFS access from EFS clients |
| VPC | FirewallVPC-LabStack |
| Protocol | TCP |
| Port | 2049 |
| Inbound source | EFSClient security group |

Port TCP 2049 is used by the Network File System (NFS) protocol, allowing authorized EC2 instances to access the EFS file system.

![EFS security group created](images/securitygroupCriada.png)

## 2. Creating the Amazon EFS File System

A new EFS file system was created with the following configuration:

| Configuration | Value |
|---|---|
| File system name | My First EFS File System |
| VPC | FirewallVPC-LabStack |
| Performance mode | General Purpose |
| Mount targets | 2 |
| Subnets | PrivateSubnet1-LabStack and PrivateSubnet2-LabStack |
| Security group | EFS Mount Target |

Two mount targets were configured in different Availability Zones, allowing EC2 instances in the VPC to access the shared file system.

![Amazon EFS file system created](images/Efscriado.png)

## 3. Connecting to the EC2 Instance

AWS Systems Manager Session Manager was used to establish a terminal session with the Linux EC2 instance.

This provided command-line access without requiring a direct SSH connection.

## 4. Installing EFS Utilities and Mounting the File System

The Amazon EFS utilities package was installed to simplify the mounting process.

```bash
sudo dnf install -y amazon-efs-utils
```

A directory named `efs` was created to serve as the mount point:

```bash
sudo mkdir efs
```

The lab also included installing Python pip and the Botocore library:

```bash
sudo dnf install python3-pip -y

pip3 install botocore
```

The file system was mounted using the EFS mount helper with TLS enabled:

```bash
sudo mount -t efs -o tls <file-system-id>:/ efs
```

The available and used storage space was checked with:

```bash
sudo df -hT
```

The output confirmed that the EFS file system was mounted using the NFSv4 protocol.

![EFS utilities installation and terminal commands](images/comandoefsutils.png)

## 5. Testing EFS Performance with FIO

FIO (Flexible I/O Tester) was used to perform a synthetic write performance benchmark on the EFS file system.

First, FIO was installed:

```bash
sudo dnf install fio -y
```

The following command executed a write test using a 2 GB test file:

```bash
sudo fio --name=fio-efs --filesize=2G --filename=./efs/fio-efs-test.img --bs=1M --nrfiles=1 --direct=1 --sync=0 --rw=write --iodepth=200 --ioengine=libaio
```

The benchmark provided performance information such as:

- Write bandwidth.
- IOPS (Input/Output Operations Per Second).
- I/O latency.
- CPU utilization.

This exercise demonstrated how to evaluate the performance characteristics of an EFS file system under a write workload.

## 6. Monitoring EFS with Amazon CloudWatch

Amazon CloudWatch was used to examine the performance metrics collected for the EFS file system.

The `PermittedThroughput` metric was selected under EFS File System Metrics.

This metric provides visibility into the throughput available to the file system.

The lab demonstrated how CloudWatch can help monitor storage performance and understand throughput behavior.

## 7. Knowledge Check

**Assessment result: 100%**

- Correct answers: 5
- Incorrect answers: 0
- Questions: 5
- Attempts: 2

Topics covered in the assessment:

- The purpose of connecting to an EC2 instance.
- Monitoring EFS performance with CloudWatch.
- Mounting an EFS file system on Linux.
- Security group configuration for NFS access.
- Accessing the AWS Management Console through the lab environment.

## Key Takeaways

Through this lab, I gained practical experience with:

- Creating and configuring Amazon EFS file systems.
- Managing network access through security groups.
- Understanding NFS communication over TCP port 2049.
- Connecting to EC2 instances using Systems Manager Session Manager.
- Installing and using Amazon EFS utilities.
- Mounting shared file storage on Linux.
- Running storage performance benchmarks with FIO.
- Monitoring EFS performance metrics using CloudWatch.

## Technologies and Services

- Amazon Web Services (AWS)
- Amazon Elastic File System (Amazon EFS)
- Amazon EC2
- AWS Systems Manager Session Manager
- Amazon CloudWatch
- AWS VPC
- Security Groups
- Linux
- NFSv4.1
- FIO
- Bash

---

**Platform:** AWS Skill Builder  
**Lab:** Introduction to Amazon Elastic File System (EFS)  
**Lab ID:** SPL-151
