# 🌐 Building a Custom Amazon VPC with Public and Private Subnets and Amazon RDS

This project documents an AWS Skill Builder lab (SPL-13) where I built a custom Amazon VPC from scratch, with a public subnet for a web server and private subnets for a MySQL database running on Amazon RDS.

The lab demonstrates the core networking building blocks tested in the Solutions Architect path: CIDR planning, subnets, route tables, internet gateways, security groups and a multi-tier architecture where the database is never exposed to the internet.

## Architecture
![VPC Architecture](images/ArquiteturaVPC.png)

The architecture has two tiers inside a single VPC (`10.0.0.0/16`):

- **Public tier:** an EC2 web server in a public subnet, reachable through an Internet Gateway.
- **Private tier:** an Amazon RDS MySQL instance in private subnets with no route to the internet, reachable only from the web server.

## Services Used

| **Service**                 | **Purpose**                                        |
| --------------------------- | -------------------------------------------------- |
| Amazon VPC                  | Isolated virtual network                           |
| Subnets                     | Split the VPC into public and private segments     |
| Internet Gateway            | Connect the VPC to the internet                    |
| Route Tables                | Control where subnet traffic goes                  |
| Security Groups             | Instance-level virtual firewall                    |
| Amazon EC2                  | Web server running the address book application    |
| Amazon RDS (MySQL)          | Managed relational database                        |
| DB Subnet Group             | Tells RDS which subnets it can use                 |

## Network Design

| **Resource**       | **CIDR / Value** | **Type**  | **Notes**                                  |
| ------------------ | ---------------- | --------- | ------------------------------------------ |
| My VPC             | `10.0.0.0/16`    | VPC       | 65,536 IP addresses                        |
| Public 1           | `10.0.1.0/24`    | Public    | Auto-assign public IPv4 enabled            |
| Private 1          | `10.0.2.0/24`    | Private   | First AZ, used by RDS                      |
| Private 2          | `10.0.3.0/24`    | Private   | Second AZ, required by the DB subnet group |
| Internet Gateway   | `My IG`          | IGW       | Attached to My VPC                         |
| Public Route Table | `0.0.0.0/0 → IGW`| Route table | Associated only with Public 1            |

> AWS reserves 5 IP addresses in every subnet, so a `/24` gives 251 usable addresses, not 256.

## Traffic Flow

```
Internet User
      │
      │  HTTP (port 80)
      ▼
Internet Gateway (My IG)
      │
      ▼
Public Route Table (0.0.0.0/0 → IGW)
      │
      ▼
Public Subnet (10.0.1.0/24)
      │
Security Group: Web server (HTTP from anywhere)
      │
      ▼
EC2 Web Server (Amazon Linux 2023)
      │
      │  MySQL (port 3306)
      ▼
Security Group: Database (MySQL only from the Web server SG)
      │
      ▼
Private Subnets (10.0.2.0/24 and 10.0.3.0/24)
      │
      ▼
Amazon RDS MySQL (myDB)
```

## How it Works

### 1. Creating the VPC

I created the VPC `My VPC` with the CIDR block `10.0.0.0/16`. By default, a new VPC only has a local route, so nothing inside it can reach the internet yet.

### 2. Making a Subnet Public

Creating a subnet called "Public 1" does not make it public. A subnet only becomes public when its route table has a route to an Internet Gateway. The steps were:

1. Create the subnet `Public 1` and enable auto-assign public IPv4.
2. Create and attach the Internet Gateway `My IG` to the VPC.
3. Create the `Public Route Table` and add the route `0.0.0.0/0 → My IG`.
4. Associate `Public 1` with this route table.

![Public route added](images/Rotapublicaadd.png)


### 3. Web Server Security Group

I created the `Web server` security group with one inbound rule: HTTP (port 80) from `Anywhere-IPv4`. Security groups are stateful, so the response traffic is allowed automatically.

### 4. Launching the Web Server

I launched an EC2 instance (`t3.micro`, Amazon Linux 2023) in `Public 1` using a User Data script that installs Apache and PHP and downloads the address book application.

![EC2 instance running](images/instanciasendoexecutada.png)

![Web application](images/web.png)

### 5. Private Subnets and the Database Security Group

I created `Private 1` and `Private 2` in two different Availability Zones. The `Database` security group allows MySQL/Aurora (port 3306) only when the source is the **security group of the web server**, not an IP range.


![MySQL security group](images/Securitygroupdomysql.png)

### 6. DB Subnet Group and RDS Database

Amazon RDS requires a DB Subnet Group with subnets in at least two Availability Zones, even when the database itself is Single-AZ. I created `My Subnet Group` with the two private subnets and then launched a MySQL 8.0 database (`db.t3.micro`) with **Public access: No**.

![RDS database created](images/dbcriado.png)

### 7. Connecting the Application to the Database

Using the RDS endpoint, I configured the application running in the public subnet to connect to the database in the private subnet. After connecting, the address book loaded, and I tested adding and removing contacts.

![Address Book](images/addressbook.png)

## Key Concepts Learned

- Amazon VPC and CIDR block planning
- Public vs private subnets
- Internet Gateway
- Route tables and the `0.0.0.0/0` route
- Security groups (stateful, instance level)
- Security group referencing another security group
- DB Subnet Groups
- Multi-AZ subnet requirement for RDS
- Multi-tier architecture
- Principle of least privilege
- Amazon RDS in a private subnet

## Solutions Architect Notes

### What makes a subnet public?

A subnet is public only when its route table has a route to an Internet Gateway. The name, the CIDR and the auto-assign public IP setting do not make it public on their own.

| **Public Subnet**                       | **Private Subnet**                         |
| --------------------------------------- | ------------------------------------------ |
| Route table has `0.0.0.0/0 → IGW`       | Route table only has the `local` route     |
| Instances can have public IPs           | Instances use private IPs only             |
| Reachable from the internet             | Not reachable from the internet            |
| Web servers, load balancers, bastions   | Databases, application servers, back ends  |

### Why use a security group as the source?

Instead of allowing an IP range, the database accepts traffic only from resources that belong to the `Web server` security group. If the web server IP changes or more web servers are added later, the rule keeps working without any edit.

```
Web server SG ──(3306)──▶ Database SG   ✅ allowed
Internet      ──(3306)──▶ Database SG   ❌ blocked
```

### Security Group vs Network ACL

| **Security Group**           | **Network ACL**                    |
| ---------------------------- | ---------------------------------- |
| Instance level               | Subnet level                       |
| Stateful                     | Stateless                          |
| Allow rules only             | Allow and deny rules               |
| All rules evaluated          | Rules evaluated in number order    |

### Internet Gateway vs NAT Gateway

| **Internet Gateway**                          | **NAT Gateway**                                   |
| --------------------------------------------- | ------------------------------------------------- |
| Two-way internet access                       | Outbound-only internet access                     |
| Used by public subnets                        | Used by private subnets                           |
| Free, horizontally scaled and highly available| Charged per hour and per GB processed             |

In this lab the private subnets have no internet access at all, which is the most secure option for a database. If the database needed to download patches, a NAT Gateway would be added in a public subnet.

### Exam traps

> The subnet is named "Public" but instances cannot reach the internet. → Check the route table, there is no route to the Internet Gateway.

> RDS creation fails with a subnet error. → A DB Subnet Group needs subnets in at least two Availability Zones.

> The web server cannot reach the database. → Check that the Database security group allows port 3306 from the web server's security group.

> Creating an Internet Gateway is enough to give internet access. → No, it must also be attached to the VPC and referenced in a route table.

## Production Considerations

This lab was simplified to run quickly. In a production architecture I would change:

| **In this lab**                  | **In production**                                          |
| -------------------------------- | ---------------------------------------------------------- |
| Single-AZ RDS                    | Multi-AZ deployment for high availability                  |
| Automated backups disabled       | Automated backups and snapshots enabled                    |
| One web server in one AZ         | Multiple web servers behind an Application Load Balancer   |
| HTTP only                        | HTTPS with a certificate from AWS Certificate Manager      |
| Password typed in the app        | Credentials stored in AWS Secrets Manager                  |
| No access for patching           | SSM Session Manager and a NAT Gateway when needed          |

## Well-Architected Mapping

| **Pillar**             | **How this lab relates**                                      |
| ---------------------- | ------------------------------------------------------------- |
| Security               | Database isolated in private subnets, least privilege rules   |
| Reliability            | Subnets in two AZs prepare the design for Multi-AZ            |
| Performance Efficiency | Right-sized instances (`t3.micro`, `db.t3.micro`)             |
| Cost Optimization      | Burstable instances, storage autoscaling disabled             |

## Real-World Applications

This pattern is the foundation of most web workloads on AWS.

- Web applications with a database back end
- E-commerce platforms
- Internal business systems
- SaaS applications
- Content management systems
- APIs with relational storage

## What I Learned

Through this lab I learned how to design a network on AWS from scratch instead of relying on the default VPC. I understood that what makes a subnet public is its route table and not its name, why databases belong in private subnets, and how security groups can reference each other to enforce least privilege between tiers.

I also learned why RDS requires subnets in two Availability Zones, how a DB Subnet Group works, and how the public and private tiers communicate inside the same VPC while keeping the database unreachable from the internet.
