
# Introduction to Amazon Elastic Block Store (Amazon EBS)

Hands-on lab completed through **AWS Skill Builder**.

## Overview

This lab explores Amazon Elastic Block Store (Amazon EBS), a block storage service designed for use with Amazon EC2 instances.

The activities covered creating and attaching EBS volumes, configuring file systems, modifying volume capacity and performance, creating snapshots, and restoring volumes from snapshots.

## Objectives

- Create and attach an EBS volume to an EC2 instance.
- Configure a file system and mount the volume on Linux.
- Increase EBS volume capacity and extend the file system.
- Modify volume type and performance settings.
- Create EBS snapshots.
- Restore an EBS volume from a snapshot.

## 1. Creating and Attaching an EBS Volume

The first task involved identifying and naming the existing EBS boot volumes, then creating a new volume for an application.

The new volume was configured with the following settings:

| Configuration | Value |
|---|---|
| Volume name | New_App_Main |
| Volume type | gp3 |
| Size | 30 GiB |
| IOPS | 3,000 |
| Throughput | 250 MiB/s |
| Encryption | Enabled |
| KMS key | aws/ebs |

The volume was created in the same Availability Zone as the target EC2 instance and attached to the `New_App` instance using `/dev/sdf`.

![EBS volume architecture](images/EBSDiagram.png)

![Initial EBS volumes](images/VolumesIniciais.png)

![New EBS volume created](images/VolumeCriado.png)

## 2. Configuring the File System

After attaching the volume, I connected to the Linux EC2 instance and configured the storage device.

The main steps were:

1. Create an ext3 file system.
2. Create a mount point.
3. Mount the volume.
4. Configure automatic mounting through `/etc/fstab`.
5. Create a test file and verify the available storage.

Commands used:

```bash
sudo mkfs -t ext3 /dev/nvme1n1

sudo mkdir /mnt/data-store

sudo mount /dev/nvme1n1 /mnt/data-store

sudo nano /etc/fstab
```

The following entry was added to `/etc/fstab`:

```text
/dev/sdf /mnt/data-store ext3 defaults,noatime 1 2
```

A test file was created to verify that the volume could store data:

```bash
sudo touch /mnt/data-store/file.txt
```

Storage information was checked with:

```bash
df -h
```

![Linux terminal commands](images/Comandos1.png)

![Additional terminal commands](images/Comandos2.png)

## 3. Increasing EBS Volume Capacity

The `New_App_Main` volume was modified from 30 GiB to 50 GiB.

Increasing the volume size in the AWS console does not automatically expand the file system. The operating system must also be configured to use the additional capacity.

The file system was expanded with:

```bash
sudo resize2fs /dev/nvme1n1
```

The updated storage capacity was verified using:

```bash
lsblk
df -h
```

![Volume size increased to 50 GiB](images/GbiEm30.png)

![Expanded volume capacity](images/GiBEm50.png)

![File system expansion in the terminal](images/ExpandindoVolumeTerminal.png)

## 4. Modifying EBS Volume Performance

The lab also involved modifying an existing volume named `AppLogs`.

Its configuration was changed from gp2 to gp3, with the following performance settings:

| Configuration | Original | Updated |
|---|---:|---:|
| Volume type | gp2 | gp3 |
| IOPS | 3,000 | 6,000 |
| Throughput | 125 MiB/s | 250 MiB/s |

This demonstrated how gp3 volumes allow IOPS and throughput to be provisioned independently of volume size.

![AppLogs volume configuration](images/Applogs.png)

![IOPS configuration](images/ApplogsIOPS.png)

## 5. Creating an EBS Snapshot

A snapshot was created from the `New_App_Main` volume.

Configuration:

| Setting | Value |
|---|---|
| Description | Snapshot of App_Main |
| Name tag | App_Main_Snap |

EBS snapshots provide point-in-time backups that can be used to create new volumes with the data captured at the time of the snapshot.

![EBS snapshot creation](images/appmainsnapshot.png)

## 6. Restoring a Volume from a Snapshot

The snapshot was used to create a new EBS volume named `Restored_App_Main`.

The restored volume was configured with a size of 55 GiB and attached to the `New_App` EC2 instance.

The volume was then mounted at `/mnt/data-store2`, and the file system was expanded.

The restored data was verified by checking the original test file.

Commands used:

```bash
sudo mkdir /mnt/data-store2

sudo mount /dev/nvme2n1 /mnt/data-store2

sudo resize2fs /dev/nvme2n1

ls -l /mnt/data-store2/
```

![Snapshot restoration verification](images/VerificandoRestauraçãoTerminal.png)

## 7. Knowledge Check

**Assessment result: 83%**

- Correct answers: 5
- Incorrect answers: 1
- Questions: 6
- Attempts: 2

Topics covered in the assessment:

- Recommended Linux device names for additional EBS volumes.
- Availability Zone requirements for EBS volume attachment.
- Extending file systems after increasing volume capacity.
- File system creation and mounting.
- gp3 performance configuration (IOPS and throughput).
- EBS snapshot storage and durability.

## Key Takeaways

Through this lab, I gained practical experience with:

- Managing EBS volumes attached to EC2 instances.
- Configuring Linux file systems and mount points.
- Making storage persistent across system restarts using `/etc/fstab`.
- Expanding file systems after increasing EBS capacity.
- Adjusting gp3 performance settings.
- Creating snapshots and restoring volumes from backups.

## Technologies and Services

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon EBS
- EBS Snapshots
- AWS Key Management Service (AWS KMS)
- Linux
- Bash

---

**Platform:** AWS Skill Builder  
**Lab:** Introduction to Amazon Elastic Block Store (Amazon EBS)
