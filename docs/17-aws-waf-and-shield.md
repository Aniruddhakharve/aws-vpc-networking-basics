# 🛡️ AWS WAF and Shield — Protect an Application Load Balancer

## 📌 Overview

In this lab, we built an internet-facing Application Load Balancer (ALB) with two private Ubuntu EC2 backend servers, then protected the ALB with an AWS WAF **Protection pack (web ACL)**.

The lab demonstrates how AWS WAF inspects incoming HTTP requests before the ALB forwards allowed requests to backend servers. A regional IPv4 IP set and a custom IP-based rule were used to block one test client address. We verified the block with an HTTP `403 Forbidden` response, changed the rule to Count mode to verify that access returned, and finally restored the rule to Block.

The AWS Console used the newer **Protection packs (web ACLs)** experience. Follow the current console wording in this guide; older tutorials may refer to the older Web ACL creation workflow.

### Lab flow

```text
Internet Client
      |
      v
Public Internet
      |
      v
Internet Gateway (waf-lab-igw)
      |
      v
Internet-facing ALB (waf-lab-alb)
      |
      | HTTP :80 - Allowed requests
      v
Target Group (waf-backend-tg)
      |
      +---------------------------+
      |                           |
      v                           v
waf-backend-a                 waf-backend-b
Private Subnet A              Private Subnet B
Apache :80                    Apache :80
```

**AWS WAF association:** The Regional Protection Pack (`waf-networking-lab-protection`) is associated with `waf-lab-alb`. It evaluates incoming web requests and determines whether they should be allowed, counted, or blocked. WAF is not a separately deployed network appliance or an additional network hop.

Requests matching the custom blocking rule receive HTTP `403 Forbidden` and are not forwarded to the backend targets.

The backend EC2 instances have no public IPv4 addresses and accept application HTTP traffic only from the ALB Security Group.

---

## 📚 Table of Contents

- [1. What is AWS WAF?](#1-what-is-aws-waf)
- [2. Why Do We Need AWS WAF?](#2-why-do-we-need-aws-waf)
- [3. Services and Concepts Used](#3-services-and-concepts-used)
- [4. Lab Architecture](#4-lab-architecture)
- [5. Lab Environment and Resource Inventory](#5-lab-environment-and-resource-inventory)
- [6. Security Group Design and Traffic Flow](#6-security-group-design-and-traffic-flow)
- [7. Route Table Design and Traffic Flow](#7-route-table-design-and-traffic-flow)
- [8. Hands-On Implementation](#8-hands-on-implementation)
- [9. End-to-End Testing and Results](#9-end-to-end-testing-and-results)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Important Practical Lessons](#11-important-practical-lessons)
- [12. Interview Questions](#12-interview-questions)
- [13. How to Explain This Lab in an Interview](#13-how-to-explain-this-lab-in-an-interview)
- [14. Quick Revision Cheat Sheet](#14-quick-revision-cheat-sheet)
- [15. Cleanup](#15-cleanup)
- [16. Final Lab Result](#16-final-lab-result)

---

## 1. 🎯 What is AWS WAF?

**AWS WAF (Web Application Firewall)** is a service that helps protect web applications from unwanted or malicious HTTP and HTTPS requests.

It evaluates incoming web requests against configured rules. Depending on the matching rule, AWS WAF can allow, block, count, or apply other supported actions to a request.

In this lab, AWS WAF is associated with an Application Load Balancer. It checks requests before the ALB forwards allowed traffic to the backend EC2 instances.

### What is a Protection pack (web ACL)?

In the newer AWS WAF console, the creation workflow is named **Create protection pack (web ACL)**. The protection pack groups the web request rules and associates them with the resource being protected.

For this regional lab, the protected resource is the ALB `waf-lab-alb` in `ap-south-1`.

### What is an IP set?

An **IP set** is a reusable collection of IP addresses or CIDR ranges. A WAF rule can refer to an IP set to match requests based on their source IP address.

We created the regional IPv4 IP set `waf-lab-ip-set` and added the test client's public IPv4 address using `/32` notation. `/32` represents one IPv4 address.

### What is the AWS Managed Core Rule Set?

The AWS Managed Rules **Core rule set (CRS)** is a managed group of rules maintained by AWS to detect common web request threats and suspicious patterns. We configured its individual rule actions to **Count**, so matching requests would be counted rather than blocked by those rules. A dedicated CRS matching request was not performed in this lab.

The IP-based custom rule was kept separate and used **Block** for the main negative test.

---

## 2. 🤔 Why Do We Need AWS WAF?

An ALB provides a public entry point to an application, but load balancing alone is not a web application firewall.

Without WAF, a request that reaches the ALB can be forwarded to a healthy backend if the listener and target group allow it. WAF adds request inspection before the application receives the request.

### Without AWS WAF

```text
Internet client
      |
      | HTTP request
      v
Internet-facing ALB
      |
      v
Target Group
      |
      v
Private EC2 / Apache
```

### With AWS WAF

```text
Internet client
      |
      | HTTP request
      v
AWS WAF Protection Pack
      |
      | Evaluate rules
      +----------------------+
      |                      |
   Match Block           No terminating block
      |                      |
      v                      v
 HTTP 403                 ALB :80
                             |
                             v
                        Target Group
                             |
                   +---------+---------+
                   |                   |
                   v                   v
              Backend A           Backend B
```

AWS WAF helps filter requests before they reach the application. The ALB continues to provide the application entry point and distribute allowed requests across healthy targets.

**Architecture note:** AWS WAF is associated with the ALB; it is not a separately deployed network appliance, a subnet, or an additional network hop. The diagrams in this document show the logical request-inspection sequence, not a physical network topology.

---

## 3. 🧠 Services and Concepts Used

| Service / Component | What it does | Why we used it |
|---|---|---|
| **Amazon VPC** | Provides an isolated virtual network | Keeps the ALB and backend resources in one controlled network |
| **Public subnets** | Subnets with a route to an Internet Gateway | Host the internet-facing ALB and temporary NAT Gateway |
| **Private subnets** | Subnets without a direct Internet Gateway route | Keep backend EC2 instances off the public Internet |
| **Internet Gateway (IGW)** | Provides an Internet path for resources with suitable routing and public addressing | Allows Internet clients to reach the public ALB |
| **Route tables** | Decide where subnet traffic is routed | Direct public-subnet default traffic to the IGW and keep private routing local after NAT cleanup |
| **NAT Gateway** | Allows private resources to initiate outbound IPv4 connections | Temporarily downloaded Ubuntu packages during Apache installation; removed afterwards |
| **Security Groups** | Stateful virtual firewalls attached to resources | Restrict backend HTTP access to the ALB and allow SSM endpoint communication |
| **Amazon EC2** | Provides virtual machines | Runs the two private Apache backend servers |
| **IAM role** | Gives AWS resources temporary permissions | Allows EC2 to register with and communicate with Systems Manager |
| **AWS Systems Manager (SSM)** | Manages EC2 instances without requiring inbound SSH | Lets us manage both private instances using Session Manager |
| **Interface VPC Endpoints** | Provide private connectivity to supported AWS services using endpoint network interfaces | Allow SSM communication without a NAT Gateway or public IP on the backends |
| **Application Load Balancer** | Routes HTTP/HTTPS requests at Layer 7 | Provides one public endpoint and forwards traffic to healthy targets |
| **Target Group** | Holds the backend targets and health-check configuration | Registers both Apache EC2 instances on port 80 |
| **AWS WAF Protection pack (web ACL)** | Evaluates web requests using configured rules | Protects the ALB from requests that match configured rules |
| **AWS Shield** | Managed DDoS protection with Standard and Advanced tiers | Shield Standard is automatically available to AWS customers; this lab did not subscribe to Shield Advanced or configure its additional resource protections |
| **WAF IP set** | Stores reusable IP addresses or CIDR ranges | Supplies the source-IP match list for our custom blocking rule |
| **AWS Managed Core Rule Set** | Provides AWS-maintained rules for common web request threats | Configured with individual rule actions overridden to Count; no dedicated CRS match test was performed |


### AWS WAF vs. AWS Shield — important distinction

These services complement each other, but they are not the same service:

- **AWS WAF** is a web application firewall. You explicitly configure web request rules to allow, block, count, or otherwise handle matching HTTP/HTTPS requests. In this lab, the custom IP rule and AWS Managed Core Rule Set were configured in the Protection Pack (web ACL).
- **AWS Shield Standard** provides automatic DDoS protection for AWS customers at no additional charge. It focuses on common network- and transport-layer DDoS events and does not require a separate subscription or per-resource Shield Advanced setup.
- **AWS Shield Advanced** is a separate paid subscription that provides additional DDoS detection, mitigation, visibility, and response capabilities. Subscribing alone does not automatically protect every resource; the resources must also be configured for protection.

**What this lab actually configured:** AWS WAF was configured and tested on `waf-lab-alb`. The console displayed Shield-related information, but we did not subscribe to Shield Advanced or configure a separate Shield Advanced protection plan. Do not describe this lab as a Shield Advanced implementation. Shield Standard is automatically available; it was not manually enabled as a lab step.

For current tier details, see the [AWS Shield Standard overview](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-standard-summary.html) and [Setting up AWS Shield Advanced](https://docs.aws.amazon.com/waf/latest/developerguide/getting-started-ddos.html).

---

## 4. 🏗️ Lab Architecture

### Complete Infrastructure Architecture

The following architecture diagram represents the completed AWS WAF and Shield lab infrastructure in the Mumbai Region (`ap-south-1`).

It illustrates the complete VPC architecture, Multi-AZ deployment, public and private subnets, routing configuration, Application Load Balancer, AWS WAF association, private EC2 backends, Security Groups, and Systems Manager interface endpoints.

![AWS WAF and Shield Lab - Complete Infrastructure Architecture](../architecture/AWS-WAF-and-Shield-Architecture.png)

*Figure 1: Complete AWS WAF and Shield Lab Infrastructure Architecture – ap-south-1 (Mumbai).*

### 4.1 Main Application Request Flow

The application request follows this logical path:

1. An Internet client sends an HTTP request to the public endpoint.
2. The request reaches the VPC through the Internet Gateway (`waf-lab-igw`) using public subnet routing.
3. AWS WAF evaluates the request through its Regional Protection Pack associated with `waf-lab-alb`.
4. If the request is allowed, the ALB HTTP listener forwards it to `waf-backend-tg`.
5. The Target Group selects a healthy backend instance.
6. The selected private EC2 instance processes the request using Apache HTTP Server on TCP port 80.

**Important:** AWS WAF is associated with the ALB. It performs logical web request inspection and is not a separately deployed network appliance, subnet component, or additional network hop.

### 4.2 WAF Request Evaluation

The lab demonstrates two different WAF rule behaviours:

| WAF configuration | Expected behaviour |
|---|---|
| Custom IP rule – Block | Matching client receives HTTP 403 Forbidden |
| Custom IP rule – Count | Request is evaluated but not blocked by this rule |
| AWS Managed Core Rule Set – Count | Matching requests are counted without blocking by these overridden rules |

The custom IP rule was temporarily changed to Count during testing to verify backend accessibility and was restored to Block afterward.

### 4.3 Private EC2 Management Flow

The two private EC2 instances are managed through AWS Systems Manager Session Manager.

```text
Administrator
      |
      v
AWS Systems Manager / Session Manager
      |
      | Management through Systems Manager
      v
Private EC2 Instances

Backend A SSM Agent ── HTTPS :443 ──> SSM Interface Endpoints

Backend B SSM Agent ── HTTPS :443 ──> SSM Interface Endpoints
```

The lab uses two interface VPC endpoints:

- `waf-ssm-endpoint` – `com.amazonaws.ap-south-1.ssm`
- `waf-ssmmessages-endpoint` – `com.amazonaws.ap-south-1.ssmmessages`

Both endpoint services have network interfaces in Private Subnet A and Private Subnet B, providing four endpoint ENIs across the two Availability Zones.

The SSM Agent initiates outbound HTTPS TCP 443 communication to the private endpoint ENIs. Private DNS is enabled, and communication uses the VPC local route.

No inbound SSH access, public IPv4 address, or general Internet route is required for this configured SSM communication path.

### 4.4 Network Routing and Security

The lab uses separate route tables for public and private subnet groups.

| Route table | Associated subnets | Final default route |
|---|---|---|
| `waf-public-rt` | Public Subnet A and B | `0.0.0.0/0` → `waf-lab-igw` |
| `waf-private-rt` | Private Subnet A and B | No default Internet route; VPC local route only |

The Security Groups enforce resource-level traffic restrictions:

- `waf-alb-sg` allows public HTTP access to the ALB.
- `waf-app-sg` permits application HTTP traffic only from `waf-alb-sg`.
- `waf-ssm-endpoint-sg` permits HTTPS TCP 443 from `waf-app-sg` to the SSM interface endpoint ENIs.

Route tables are associated with subnets, while Security Groups are attached to resources and their network interfaces. Neither is a physical packet-forwarding appliance.

### 4.5 Temporary NAT Gateway Provisioning

A NAT Gateway and Elastic IP were temporarily used to provide Internet access to the private instances during Apache package installation.

After Apache installation and verification:

- The temporary NAT Gateway was deleted.
- Its Elastic IP was released.
- The private route table's NAT default route was removed.
- Temporary unrestricted outbound HTTP and HTTPS Security Group rules were removed.

**Final state:** The private route table contains only the VPC local route. The NAT Gateway is not part of the final deployed architecture.

---

## 5. 🧪 Lab Environment and Resource Inventory

### AWS Region

```text
Region: Asia Pacific (Mumbai)
Region code: ap-south-1
```

Use the same Region for the VPC, EC2 instances, VPC endpoints, ALB, regional WAF protection pack, and IP set.

### VPC and subnets

| Resource | Name | CIDR | Availability Zone | Purpose |
|---|---|---|---|---|
| VPC | `waf-lab-vpc` | `10.30.0.0/16` | Mumbai | Lab network |
| Public Subnet A | Existing lab subnet name as created | `10.30.1.0/24` | `ap-south-1a` | ALB and temporary NAT placement |
| Public Subnet B | Existing lab subnet name as created | `10.30.2.0/24` | `ap-south-1b` | Second ALB Availability Zone |
| Private Subnet A | Existing lab subnet name as created | `10.30.11.0/24` | `ap-south-1a` | Backend A and SSM endpoint ENI |
| Private Subnet B | Existing lab subnet name as created | `10.30.12.0/24` | `ap-south-1b` | Backend B and SSM endpoint ENI |

The exact subnet display names were not recorded in the lab notes; use the CIDR and Availability Zone to identify each subnet when reproducing the lab. The route table names are recorded below.

### Route tables and gateway resources

| Resource | Name | Configuration / Purpose |
|---|---|---|
| Internet Gateway | `waf-lab-igw` | Attached to `waf-lab-vpc` |
| Public route table | `waf-public-rt` | Associated with both public subnets; `0.0.0.0/0` → IGW |
| Private route table | `waf-private-rt` | Associated with both private subnets; temporary NAT route during package installation, then local route only |
| Temporary NAT Gateway | NAT Gateway created in Public Subnet A | Public NAT used only for Ubuntu package downloads; deleted after Apache verification |
| Temporary Elastic IP | EIP allocated for the temporary NAT Gateway | Released after NAT deletion |

### EC2 backend instances

| Setting | Backend A | Backend B |
|---|---|---|
| Name | `waf-backend-a` | `waf-backend-b` |
| AMI | Ubuntu Server 24.04 LTS, 64-bit x86 | Ubuntu Server 24.04 LTS, 64-bit x86 |
| Instance type | `t3.micro` | `t3.micro` |
| Subnet | Private Subnet A (`10.30.11.0/24`) | Private Subnet B (`10.30.12.0/24`) |
| Availability Zone | `ap-south-1a` | `ap-south-1b` |
| Public IPv4 | Disabled / none | Disabled / none |
| Key pair | Proceed without a key pair | Proceed without a key pair |
| Root volume | 8 GiB gp3 | 8 GiB gp3 |
| IAM instance profile | `waf-ec2-ssm-role` | `waf-ec2-ssm-role` |
| Security Group | `waf-app-sg` | `waf-app-sg` |
| Application | Apache HTTP Server | Apache HTTP Server |
| Port | TCP 80 | TCP 80 |

### IAM and Systems Manager

| Resource | Name / Setting | Purpose |
|---|---|---|
| EC2 IAM role / instance profile | `waf-ec2-ssm-role` | Allows EC2 to use Systems Manager |
| AWS managed policy | `AmazonSSMManagedInstanceCore` | Required SSM managed-instance permissions |
| Interface endpoint | `waf-ssm-endpoint` | Service `com.amazonaws.ap-south-1.ssm` |
| Interface endpoint | `waf-ssmmessages-endpoint` | Service `com.amazonaws.ap-south-1.ssmmessages` |
| Endpoint DNS | Private DNS enabled | Allows service names to resolve to private endpoint interfaces |
| Endpoint subnets | Both private subnets | Provides endpoint network interfaces in both lab AZs |
| Endpoint Security Group | `waf-ssm-endpoint-sg` | Allows TCP 443 from the backend Security Group |

The lab used the `ssm` and `ssmmessages` endpoints. Before reproducing this in another account or Region, check the current SSM Agent and Region requirements for whether an additional `ec2messages` endpoint is needed.

### Security Groups

| Security Group | Attached to | Main purpose |
|---|---|---|
| `waf-alb-sg` | `waf-lab-alb` | Allows public HTTP to the ALB and HTTP from ALB to backends |
| `waf-app-sg` | Both backend EC2 instances | Allows HTTP only from the ALB Security Group and HTTPS to SSM endpoint SG |
| `waf-ssm-endpoint-sg` | SSM interface endpoint ENIs | Allows HTTPS from backend instances to endpoint ENIs |

### ALB, Target Group and WAF

| Resource | Name | Configuration |
|---|---|---|
| Target Group | `waf-backend-tg` | Instance targets; HTTP port 80; health check HTTP `/`; success code 200 |
| Application Load Balancer | `waf-lab-alb` | Internet-facing; IPv4; public subnets A and B; HTTP listener port 80 |
| WAF protection pack | `waf-networking-lab-protection` | Regional; associated with `waf-lab-alb`; default action Allow |
| WAF IP set | `waf-lab-ip-set` | Regional IPv4 IP set; one test client IPv4 address in `/32` format |
| Custom WAF rule | `waf-lab-ip-block-rule` | IP-based rule referencing `waf-lab-ip-set`; final action Block |
| Managed rule group | `AWS-AWSManagedRulesCommonRuleSet` | AWS Managed Core Rule Set; rule actions overridden to Count |

**Do not copy another person's public IP address.** When reproducing the lab, find your own current public IPv4 address and add it as `YOUR_PUBLIC_IPV4/32`. Public IP addresses can change, and the address used during this run is intentionally not published in this repository.

### ALB DNS name used in this run

```text
waf-lab-alb-760098287.ap-south-1.elb.amazonaws.com
```

AWS assigns ALB DNS names dynamically. When reproducing the lab, use the DNS name shown on your own ALB details page.

---

## 6. 🔐 Security Group Design and Traffic Flow

Security Groups are **stateful virtual firewalls**. They control permitted inbound and outbound traffic for the resources to which they are attached.

### 6.1 ALB Security Group — `waf-alb-sg`

**Inbound rules**

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| Custom TCP / HTTP | TCP | 80 | `0.0.0.0/0` | Allows Internet clients to reach the HTTP listener |

**Outbound rules**

| Type | Protocol | Port | Destination | Purpose |
|---|---|---:|---|---|
| Custom TCP / HTTP | TCP | 80 | `waf-app-sg` | Allows the ALB to send requests to backend Apache servers |

### 6.2 Backend Security Group — `waf-app-sg`

**Final inbound rules**

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| Custom TCP / HTTP | TCP | 80 | `waf-alb-sg` | Only the ALB can initiate application HTTP traffic to the backends |

There is no inbound SSH rule and no public inbound HTTP rule on the backend Security Group.

**Final outbound rules**

| Type | Protocol | Port | Destination | Purpose |
|---|---|---:|---|---|
| Custom TCP / HTTPS | TCP | 443 | `waf-ssm-endpoint-sg` | Allows SSM Agent HTTPS communication to the interface endpoints |

During Apache installation only, two temporary outbound rules were added and later removed:

| Temporary rule | Protocol | Port | Destination | Why it was temporary |
|---|---|---:|---|---|
| HTTP | TCP | 80 | `0.0.0.0/0` | Ubuntu package downloads through NAT |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Ubuntu package downloads through NAT |

After Apache was installed and tested, both Internet-bound rules were removed. The permanent HTTPS rule to `waf-ssm-endpoint-sg` was retained.

### 6.3 SSM Endpoint Security Group — `waf-ssm-endpoint-sg`

**Inbound rules**

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| Custom TCP / HTTPS | TCP | 443 | `waf-app-sg` | Allows managed EC2 instances to connect to endpoint ENIs |

The default outbound rule was retained in this lab.

### 6.4 Security Group relationships — Mermaid diagram

Security Groups are **policy controls attached to network interfaces/resources**. They are not network devices, packet-forwarding hops, or separate destinations through which packets travel. The diagram below shows the actual traffic path separately from the Security Group rules that permit it.

```mermaid
flowchart TB
    Client[Internet client] -->|HTTP TCP 80| WAF[AWS WAF Protection Pack]
    WAF -->|Allowed request| ALB[Application Load Balancer<br/>waf-lab-alb]
    ALB -->|HTTP TCP 80 to a healthy target| TG[Target group<br/>waf-backend-tg]
    TG --> A[Backend A<br/>Apache TCP 80]
    TG --> B[Backend B<br/>Apache TCP 80]

    ALB -. attached policy .-> ALBSG[ALB SG: waf-alb-sg<br/>Inbound TCP 80 from 0.0.0.0/0<br/>Outbound TCP 80 to waf-app-sg]
    A -. attached policy .-> APPSG[Backend SG: waf-app-sg<br/>Inbound TCP 80 from waf-alb-sg<br/>Outbound TCP 443 to waf-ssm-endpoint-sg]
    B -. attached policy .-> APPSG

    A -->|HTTPS TCP 443 initiated by SSM Agent| EP[SSM interface endpoint ENIs]
    B -->|HTTPS TCP 443 initiated by SSM Agent| EP
    EP -. attached policy .-> EPSG[Endpoint SG: waf-ssm-endpoint-sg<br/>Inbound TCP 443 from waf-app-sg]
```

**How to read the diagram:** the solid arrows show application or management traffic. The dotted lines show which Security Group policy is attached to each resource; they do not represent packet movement. For the application path, WAF evaluates the request, the ALB sends an allowed request to the target group, and the target group selects a healthy backend. The ALB Security Group permits outbound TCP 80 to `waf-app-sg`, while the backend Security Group permits inbound TCP 80 only from `waf-alb-sg`. For management, each backend's SSM Agent initiates outbound TCP 443 to the interface endpoint ENIs, whose Security Group allows inbound TCP 443 from `waf-app-sg`. Return traffic is allowed by the stateful Security Group connection tracking.

### 6.5 Why Security Group references are used

We used Security Group references instead of allowing backend HTTP from `0.0.0.0/0`.

This means the backend rule trusts traffic from network interfaces associated with `waf-alb-sg`, rather than trusting every public IPv4 address. It also means the ALB can communicate with the backend without making the backend directly public.

---

## 7. 🗺️ Route Table Design and Traffic Flow

A route table decides where packets leaving a subnet should go. A Security Group decides whether traffic is permitted at the resource level. Both are needed, but they solve different problems.

### 7.1 Public route table — `waf-public-rt`

Associated with Public Subnet A and Public Subnet B.

| Destination | Target | Purpose |
|---|---|---|
| `10.30.0.0/16` | `local` | Routes traffic within the VPC |
| `0.0.0.0/0` | `waf-lab-igw` | Provides the public subnet's default Internet route |

### 7.2 Private route table — `waf-private-rt`

Associated with Private Subnet A and Private Subnet B.

**Temporary state during package installation:**

| Destination | Target | Purpose |
|---|---|---|
| `10.30.0.0/16` | `local` | VPC-local communication |
| `0.0.0.0/0` | Temporary NAT Gateway | Allowed private instances to download Apache packages |

**Final state after Apache verification and NAT removal:**

| Destination | Target | Purpose |
|---|---|---|
| `10.30.0.0/16` | `local` | VPC-local communication only |

The final private route table has **no** `0.0.0.0/0` route to the NAT Gateway or Internet Gateway.

### 7.3 Route-table associations and traffic paths — Mermaid diagram

A route table is associated with a **subnet**. It does not sit in the traffic path as a forwarding appliance and it does not directly route traffic to the ALB. The ALB is deployed into the two public subnets; those subnets use `waf-public-rt`. The backend instances are deployed into the private subnets; those subnets use `waf-private-rt`.

```mermaid
flowchart TB
    Internet((Internet)) --> IGW[Internet Gateway<br/>waf-lab-igw]

    subgraph PublicSubnetA[Public Subnet A - 10.30.1.0/24 - ap-south-1a]
        ALBA[ALB node / network interface]
        NATA[Temporary NAT Gateway<br/>deleted after package installation]
    end
    subgraph PublicSubnetB[Public Subnet B - 10.30.2.0/24 - ap-south-1b]
        ALBB[ALB node / network interface]
    end
    subgraph PrivateSubnetA[Private Subnet A - 10.30.11.0/24 - ap-south-1a]
        BackendA[Backend A EC2]
    end
    subgraph PrivateSubnetB[Private Subnet B - 10.30.12.0/24 - ap-south-1b]
        BackendB[Backend B EC2]
    end

    PublicRT[Public route table: waf-public-rt<br/>10.30.0.0/16 -> local<br/>0.0.0.0/0 -> IGW]
    PrivateRT[Private route table: waf-private-rt<br/>FINAL: 10.30.0.0/16 -> local only]

    PublicRT -. subnet association .-> PublicSubnetA
    PublicRT -. subnet association .-> PublicSubnetB
    PrivateRT -. subnet association .-> PrivateSubnetA
    PrivateRT -. subnet association .-> PrivateSubnetB

    IGW -->|Internet path via public subnet routing| ALBA
    IGW -->|Internet path via public subnet routing| ALBB
    ALBA -->|VPC-local traffic to healthy targets| BackendA
    ALBA -->|VPC-local traffic to healthy targets| BackendB
    ALBB -->|VPC-local traffic to healthy targets| BackendA
    ALBB -->|VPC-local traffic to healthy targets| BackendB
    BackendA -. temporary default route during package install .-> NATA
    BackendB -. temporary default route during package install .-> NATA
    NATA -->|Public subnet default route to IGW| IGW
```

**How to read the diagram:** the dotted association lines indicate which route table is associated with each subnet; they are not packet paths. The public route table's `0.0.0.0/0` route points to the IGW, allowing Internet routing for appropriately addressed resources in those public subnets. The ALB is mapped to the public subnets. The private route table's final state contains only the VPC `local` route, so the backends have no general Internet route.

The temporary NAT path existed only while installing Apache packages. During that phase, the private route table had a default route to the NAT Gateway in Public Subnet A, and the NAT Gateway's public subnet had its default route to the IGW. The NAT Gateway was later deleted, its Elastic IP was released, and the private default route was removed after Apache was verified.

### 7.4 Why can the private instances still use SSM after NAT removal?

The private instances use interface endpoints for the SSM services. The endpoint network interfaces are inside the VPC, so the instances can reach them using the VPC's local routing. They do not need a general Internet default route for this SSM path.

---

## 8. 🚀 Hands-On Implementation

> The instructions below reproduce the lab using the AWS Management Console. Console labels can change. In particular, use the current **Protection packs (web ACLs)** workflow for AWS WAF rather than assuming the older Web ACL creation screen is present.

### 8.1 Confirm the Region and create the VPC

Open **AWS Console → VPC → Your VPCs → Create VPC**.

Create a VPC with:

| Setting | Value |
|---|---|
| Resources to create | VPC only |
| Name | `waf-lab-vpc` |
| IPv4 CIDR | `10.30.0.0/16` |
| IPv6 CIDR | No IPv6 CIDR |
| Tenancy | Default |
| DNS resolution | Enabled |
| DNS hostnames | Enabled |

Create the four subnets in the same VPC:

| Name / Identifier | CIDR | AZ | Type |
|---|---|---|---|
| Public Subnet A | `10.30.1.0/24` | `ap-south-1a` | Public |
| Public Subnet B | `10.30.2.0/24` | `ap-south-1b` | Public |
| Private Subnet A | `10.30.11.0/24` | `ap-south-1a` | Private |
| Private Subnet B | `10.30.12.0/24` | `ap-south-1b` | Private |

A subnet is considered public because its associated route table has a route to an Internet Gateway; the subnet's auto-assign public IPv4 setting is a separate option. This lab does not require enabling auto-assign public IPv4 for the ALB or NAT Gateway. Keep public IP assignment disabled when launching the backend EC2 instances.

### 8.2 Create the Internet Gateway and public route table

1. Open **VPC → Internet Gateways → Create internet gateway**.
2. Name it `waf-lab-igw`.
3. Attach it to `waf-lab-vpc`.
4. Open **VPC → Route tables → Create route table**.
5. Name it `waf-public-rt` and select `waf-lab-vpc`.
6. In Routes, retain the automatic local route and add `0.0.0.0/0` with target `waf-lab-igw`.
7. In Subnet associations, associate both public subnets.

### 8.3 Create the private route table and temporary NAT Gateway

1. Create a route table named `waf-private-rt` in `waf-lab-vpc`.
2. Associate both private subnets.
3. Allocate an Elastic IP in the EC2/VPC Elastic IP console.
4. Create a **Public** NAT Gateway in Public Subnet A using the allocated Elastic IP.
5. Wait until the NAT Gateway state is **Available**.
6. Add `0.0.0.0/0` → the NAT Gateway to `waf-private-rt` temporarily.

The NAT Gateway is needed only so that the private Ubuntu instances can download Apache packages. NAT Gateways and public IPv4 resources can incur charges. Do not leave this temporary NAT running after package installation.

### 8.4 Create the three Security Groups

Open **EC2 → Network & Security → Security Groups**. Create all three in `waf-lab-vpc`.

**A. `waf-alb-sg`**

- Inbound: TCP 80 from `0.0.0.0/0`.
- Outbound: TCP 80 to `waf-app-sg`.

If the console requires the referenced Security Group to exist first, create the Security Groups first and then edit the outbound rule to select `waf-app-sg`.

**B. `waf-app-sg`**

- Inbound: TCP 80 from `waf-alb-sg`.
- Permanent outbound: TCP 443 to `waf-ssm-endpoint-sg`.
- Temporary outbound during package installation: TCP 80 to `0.0.0.0/0` and TCP 443 to `0.0.0.0/0`.
- Do not add inbound SSH or public HTTP.

**C. `waf-ssm-endpoint-sg`**

- Inbound: TCP 443 from `waf-app-sg`.
- Retain the default outbound rule as in this lab.

Security Group references can be selected after all three groups exist. Check both inbound and outbound rules before moving to endpoint creation.

### 8.5 Create the EC2 IAM role and SSM interface endpoints

Create an IAM role:

1. Open **IAM → Roles → Create role**.
2. Trusted entity: **AWS service**.
3. Use case: **EC2**.
4. Attach the AWS-managed policy `AmazonSSMManagedInstanceCore`.
5. Name the role `waf-ec2-ssm-role`.
6. Confirm the trusted entity is `ec2.amazonaws.com`.

Create two VPC interface endpoints in **VPC → Endpoints → Create endpoint**.

**Endpoint 1**

| Setting | Value |
|---|---|
| Name | `waf-ssm-endpoint` |
| Service | `com.amazonaws.ap-south-1.ssm` |
| Type | Interface |
| VPC | `waf-lab-vpc` |
| Subnets | Private Subnet A and Private Subnet B |
| IP address type | IPv4 |
| Private DNS | Enabled |
| Security Group | `waf-ssm-endpoint-sg` |

**Endpoint 2**

| Setting | Value |
|---|---|
| Name | `waf-ssmmessages-endpoint` |
| Service | `com.amazonaws.ap-south-1.ssmmessages` |
| Type | Interface |
| VPC | `waf-lab-vpc` |
| Subnets | Private Subnet A and Private Subnet B |
| IP address type | IPv4 |
| Private DNS | Enabled |
| Security Group | `waf-ssm-endpoint-sg` |

Use the default endpoint policy for this lab. Wait until both endpoints show **Available**. These two endpoints were the endpoints created and tested in this lab; do not assume they are the complete endpoint set for every Systems Manager feature or every environment. Before reproducing, check the current AWS Systems Manager documentation for the exact endpoint requirements for your Region, SSM Agent version, enabled features, and network design. Depending on those factors, additional service endpoints or connectivity (for example, for agent updates, other Systems Manager capabilities, or integrations) may be required. Keep endpoint private DNS, subnet placement, endpoint Security Group rules, DNS resolution, and instance-side HTTPS egress in the troubleshooting checklist.

### 8.6 Launch Backend A

Open **EC2 → Instances → Launch instances**.

| Setting | Value |
|---|---|
| Name | `waf-backend-a` |
| AMI | Ubuntu Server 24.04 LTS, 64-bit x86 |
| Instance type | `t3.micro` |
| Key pair | Proceed without a key pair |
| VPC | `waf-lab-vpc` |
| Subnet | Private Subnet A (`10.30.11.0/24`) |
| Public IP | Disabled |
| Security Group | `waf-app-sg` |
| Root volume | 8 GiB gp3 |
| IAM instance profile | `waf-ec2-ssm-role` |

Use this User Data script:

```bash
#!/bin/bash
apt-get update -y
apt-get install -y apache2

systemctl enable apache2
systemctl start apache2

cat > /var/www/html/index.html <<'HTML'
<h1>WAF Lab - Backend A</h1>
<p>Served by waf-backend-a</p>
HTML
```

Launch the instance. Wait for **Running** and **2/2 status checks passed**. In Systems Manager → Fleet Manager → Managed nodes, verify that the instance's Ping status becomes **Online**.

Connect using **EC2 → Instances → select `waf-backend-a` → Connect → Session Manager → Connect**. Verify:

```bash
sudo systemctl is-active apache2
curl http://localhost
```

Expected output includes:

```text
active
<h1>WAF Lab - Backend A</h1>
<p>Served by waf-backend-a</p>
```

### 8.7 Launch Backend B

Repeat the EC2 launch process with:

| Setting | Value |
|---|---|
| Name | `waf-backend-b` |
| AMI | Ubuntu Server 24.04 LTS, 64-bit x86 |
| Instance type | `t3.micro` |
| Key pair | Proceed without a key pair |
| VPC | `waf-lab-vpc` |
| Subnet | Private Subnet B (`10.30.12.0/24`) |
| Public IP | Disabled |
| Security Group | `waf-app-sg` |
| Root volume | 8 GiB gp3 |
| IAM instance profile | `waf-ec2-ssm-role` |

Use this User Data script:

```bash
#!/bin/bash
apt-get update -y
apt-get install -y apache2

systemctl enable apache2
systemctl start apache2

cat > /var/www/html/index.html <<'HTML'
<h1>WAF Lab - Backend B</h1>
<p>Served by waf-backend-b</p>
HTML
```

Wait for Running, 2/2 status checks, and SSM Ping status **Online**. Connect through Session Manager and verify:

```bash
sudo systemctl is-active apache2
curl http://localhost
```

Expected output includes:

```text
active
<h1>WAF Lab - Backend B</h1>
<p>Served by waf-backend-b</p>
```

### 8.8 Remove temporary NAT access

After both local Apache tests succeed:

1. Edit `waf-app-sg` outbound rules.
2. Delete the temporary TCP 80 → `0.0.0.0/0` rule.
3. Delete the temporary TCP 443 → `0.0.0.0/0` rule.
4. Retain TCP 443 → `waf-ssm-endpoint-sg`.
5. Edit `waf-private-rt` and remove `0.0.0.0/0` → NAT Gateway.
6. Confirm only `10.30.0.0/16` → `local` remains in the private route table.
7. Delete the temporary NAT Gateway and wait for deletion to complete.
8. Release the Elastic IP that was allocated for that NAT Gateway.
9. Verify both instances remain manageable through SSM.

Do not delete the SSM interface endpoints at this stage. They provide the private management path used by the lab.

### 8.9 Create the Target Group

Open **EC2 → Target Groups → Create target group**.

| Setting | Value |
|---|---|
| Target type | Instances |
| Target group name | `waf-backend-tg` |
| Protocol | HTTP |
| Port | 80 |
| IP address type | IPv4 |
| VPC | `waf-lab-vpc` |
| Protocol version | HTTP1 |
| Health check protocol | HTTP |
| Health check path | `/` |
| Health check port | Traffic port |
| Success code | `200` |

Register `waf-backend-a` and `waf-backend-b`, both on port 80. Create the target group and verify the targets become **Healthy** after the ALB is associated and health checks succeed.

### 8.10 Create the internet-facing ALB

Open **EC2 → Load Balancers → Create load balancer → Application Load Balancer**.

| Setting | Value |
|---|---|
| Name | `waf-lab-alb` |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | `waf-lab-vpc` |
| Availability Zones | `ap-south-1a` and `ap-south-1b` |
| Subnets | Public Subnet A and Public Subnet B |
| Security Group | `waf-alb-sg` |
| Listener | HTTP :80 |
| Default action | Forward to `waf-backend-tg` |

Create the ALB and wait until its state is **Active**. Verify that both targets are **Healthy**.

Open the ALB DNS name in a browser:

```text
http://<YOUR-ALB-DNS-NAME>
```

The backend response should identify either Backend A or Backend B. Repeat requests to observe both servers. Do not expect strict alternation for every refresh.

### 8.11 Create the regional AWS WAF Protection Pack

Open **AWS WAF & Shield → Protection packs (web ACLs) → Create protection pack (web ACL)**.

The following steps record the AWS Console flow observed during this lab. AWS may change console labels, page order, available choices, and Protection Pack terminology. Treat the names below as the observed workflow, not a guarantee that every account or future console version will display identical screens. If the console has changed, use the current AWS WAF documentation and verify the resulting web ACL configuration after creation.

1. **Tell us about your app**
   - App category: `Other`
   - App focus: `Web`
2. **Select resources to protect**
   - Select `waf-lab-alb` (Application Load Balancer).
3. **Choose initial protections**
   - Select **Build your own pack from all of the protections AWS WAF offers** (the “You build it” option).
4. **Name and describe**
   - Name: `waf-networking-lab-protection`
   - Description: `AWS WAF protection for the WAF networking lab Application Load Balancer. Includes custom IP blocking and AWS Core Rule Set configured in Count mode.`
5. **Customize protection pack (web ACL)**
   - Leave the CloudWatch Logs log group empty; full WAF logging was not enabled in this lab.
   - Leave **Include in cross-Region analytics** unchecked.
6. Add the custom IP rule and managed Core rule set as described below.
7. Create the protection pack.

The wizard did not display a Default action field in the observed creation view. After creation, the protection pack's **Protection pack (web ACL) behavior** showed **Default action: Allow**. Verify this after creation rather than assuming it from the creation wizard.

### 8.12 Create the regional IPv4 IP set

Open **AWS WAF & Shield → IP sets → Create IP set**.

| Setting | Value |
|---|---|
| Scope | Regional |
| IP set name | `waf-lab-ip-set` |
| Description | `IPv4 address set for WAF lab blocking test` |
| IP version | IPv4 |
| IP addresses | `YOUR_PUBLIC_IPV4/32` |

Replace the placeholder with your current public IPv4 address. Do not use a private address such as `192.168.x.x`, `10.x.x.x`, or an address copied from this document. Use `/32` to match one IPv4 address.

Create the IP set. Confirm it appears in the IP sets list with Regional scope and IPv4 version.

### 8.13 Add the custom IP-based Block rule

Return to the protection pack creation/edit workflow and add a **Custom rule → IP-based rule**.

Configure:

| Setting | Value |
|---|---|
| Action | Block |
| Rule name | `waf-lab-ip-block-rule` |
| Use existing IP set | Enabled |
| IP address list | `waf-lab-ip-set` |
| Negate statement (NOT) | Unchecked |
| Source IP address for origin | Source IP address |
| Custom response | Leave optional setting unchanged |
| Labels | Leave optional setting unchanged |

The rule should match requests whose source IP is present in the IP set. Do not enable the NOT option; that would reverse the match logic. Use **Source IP address**, not an IP address extracted from a request header, for this direct client-to-ALB test.

Add the rule.

### 8.14 Add AWS Managed Core Rule Set in Count mode

Under **Add rules → AWS-managed rule group → Free → Core rule set**, select the Core rule set.

Use the default version available in the console. Managed rule versions can change over time, so do not rely on an old version string when reproducing the lab.

Configure:

| Setting | Value |
|---|---|
| Inspection | All requests |
| Override rule group | Unchecked |
| Override all rule actions | Count |

The new console displayed individual CRS rule actions. Use **Override all rule actions → Count** so that each individual managed rule action is set to Count. Do not confuse this with the separate **Override rule group** checkbox, which changes the rule group's overall action but leaves individual rule actions unchanged.

Add the rule group. The protection pack showed the managed rule group as `AWS-AWSManagedRulesCommonRuleSet`.

### 8.15 Create, associate and verify the Protection Pack

Create the Protection Pack. Console labels and workflow steps can change over time and may vary by account or Region. After creation, verify the actual resource association and rule configuration rather than relying only on the wizard's review screen. Then verify:

- Name: `waf-networking-lab-protection`.
- Protected resource: `waf-lab-alb`.
- Scope: Regional.
- Default action: Allow.
- Custom IP rule: `waf-lab-ip-block-rule` with Block as its test/final action.
- IP set reference: `waf-lab-ip-set`.
- Managed rule group: `AWS-AWSManagedRulesCommonRuleSet` with individual rule actions set to Count.

Open **Manage resources** and confirm `waf-lab-alb` is associated. The ALB resource settings observed in this lab showed:

- Web request body inspection limit: Default (8 KB).
- Resource-level DDoS protection: Protection against low reputation sources — Active under DDoS.

These resource-level settings were left at their displayed values. They are not the custom IP rule or the CRS rule. The lab did not create a separate AWS Shield Advanced subscription or configure a standalone Shield Advanced protection plan.

---

## 9. 🧪 End-to-End Testing and Results

The tests below record what was actually verified in this run. Do not mark the unperformed CRS match or sampled-request inspection as completed.

### Test 1 — Verify SSM connectivity

In **Systems Manager → Fleet Manager → Managed nodes**, confirm both backend instances have Ping status **Online**.

### Test 2 — Verify Apache on Backend A

Connect using Session Manager and run:

```bash
sudo systemctl is-active apache2
curl http://localhost
```

Observed result:

```text
active
<h1>WAF Lab - Backend A</h1>
<p>Served by waf-backend-a</p>
```

### Test 3 — Verify Apache on Backend B

Run the same commands in the Backend B Session Manager session.

Observed result:

```text
active
<h1>WAF Lab - Backend B</h1>
<p>Served by waf-backend-b</p>
```

### Test 4 — Verify Target Group health

Open **EC2 → Target Groups → `waf-backend-tg` → Targets**.

Observed result:

| Target | Port | Result |
|---|---:|---|
| `waf-backend-a` | 80 | Healthy |
| `waf-backend-b` | 80 | Healthy |

### Test 5 — Baseline ALB access

Open the ALB DNS name using HTTP. The lab returned both unique pages through the same ALB DNS endpoint:

- `WAF Lab - Backend A` / `Served by waf-backend-a`
- `WAF Lab - Backend B` / `Served by waf-backend-b`

This verifies that both backend instances served application traffic through the ALB. It does not prove strict alternating behavior, and strict alternation is not expected.

### Test 6 — Verify WAF blocks the test IP

Ensure the IP-based rule is set to **Block** and the IP set contains the current public IPv4 address of the test client in `/32` format.

From that same public Internet connection, open:

```text
http://<YOUR-ALB-DNS-NAME>
```

Observed result in this lab:

```text
403 Forbidden
```

This confirms that the request from the IP in `waf-lab-ip-set` matched `waf-lab-ip-block-rule` and was blocked before reaching the backend application.

### Test 7 — Change the IP rule to Count and verify access

For the recovery test, change `waf-lab-ip-block-rule` from **Block** to **Count** and save the rule.

Refresh the same ALB URL from the same client connection.

Observed result:

```text
WAF Lab - Backend A
Served by waf-backend-a
```

The response showed that the request was no longer terminated by the custom IP rule. Count evaluates and records a match but does not block the request.

### Test 8 — Restore the final Block action

After confirming access was restored, change `waf-lab-ip-block-rule` back to **Block** and save it.

The final rule action for this lab is **Block**. The test client's IP remains in the IP set, so requests from that same public IP are expected to receive HTTP 403 while the rule remains enabled.

### Test result summary

| Test | Expected / Observed result | Status |
|---|---|---|
| Backend A SSM Ping | Online | ✅ Verified |
| Backend B SSM Ping | Online | ✅ Verified |
| Backend A Apache | Active; unique page returned | ✅ Verified |
| Backend B Apache | Active; unique page returned | ✅ Verified |
| Target Group | Both targets Healthy | ✅ Verified |
| Baseline ALB | Both backend pages reached through ALB | ✅ Verified |
| WAF association | `waf-lab-alb` associated | ✅ Verified |
| Default WAF action | Allow | ✅ Verified after creation |
| Custom IP rule Block test | HTTP 403 | ✅ Verified |
| Custom IP rule Count recovery test | Backend page returned (HTTP success) | ✅ Verified |
| Final custom IP action | Restored to Block | ✅ Verified |
| CRS Count-specific match | No matching test request performed | Not tested |
| Sampled request details | Not verified during this lab | Not verified |
| Full WAF logging | Not enabled in the creation workflow | Disabled for this lab |
| Temporary NAT cleanup | NAT deleted and EIP released | ✅ Verified by user |

---

## 10. 🛠️ Troubleshooting

| Problem | Checks |
|---|---|
| Private EC2 is not SSM Online | Check EC2 IAM role, `AmazonSSMManagedInstanceCore`, SSM Agent, endpoint state, Private DNS, endpoint SG inbound TCP 443, backend SG outbound TCP 443, and subnet/AZ placement |
| Apache installation fails | While the temporary NAT is still present, check NAT state, private route `0.0.0.0/0`, public route to IGW, DNS, and temporary outbound TCP 80/443 rules |
| Apache is not active | Use Session Manager; check `sudo systemctl status apache2` and package installation output |
| Local `curl` fails | Check Apache service, port 80 listener, and `/var/www/html/index.html` |
| Target is unhealthy | Check target registration, Apache service, HTTP port 80, health path `/`, success code 200, and the ALB-to-backend Security Group chain |
| ALB is not reachable | Check ALB state, public subnet mapping, public route table, IGW attachment, listener HTTP 80, and `waf-alb-sg` inbound rule |
| ALB cannot reach backend | Check `waf-alb-sg` outbound TCP 80 to `waf-app-sg` and `waf-app-sg` inbound TCP 80 from `waf-alb-sg` |
| WAF does not block the test client | Check the client's current public IPv4, `/32` CIDR, IP set scope Regional, WAF scope/Region, rule action Block, rule priority, and ALB association |
| WAF returns 403 unexpectedly | Check whether the client IP is in the IP set and whether another WAF rule is also blocking the request |
| Access does not return after changing to Count | Confirm the rule update was saved and propagated; check other WAF rules and the ALB/target health |

Change one relevant setting at a time. Avoid randomly modifying multiple Security Groups, routes, or WAF rules while troubleshooting.

---

## 11. 🧠 Important Practical Lessons

### 1. WAF and ALB perform different jobs

The ALB provides a public application endpoint and forwards requests to targets. AWS WAF evaluates web requests and applies request-inspection rules before the application receives allowed traffic.

### 2. A public ALB does not require public backend instances

The ALB is placed in public subnets. Backend EC2 instances can remain in private subnets without public IP addresses. The ALB reaches them over private VPC networking.

### 3. Security Group chaining limits who can reach the backend

The backend Security Group accepts TCP 80 from `waf-alb-sg`, not from all IPv4 addresses. This makes the ALB the intended application entry point.

### 4. Route tables and Security Groups are not interchangeable

Route tables select a network path. Security Groups permit or deny traffic at the resource. A valid route does not override a Security Group denial.

### 5. NAT Gateway was temporary

The NAT Gateway and EIP were needed only to install Apache. Once the software was installed and tested, the Internet-bound egress rules and private NAT default route were removed, then the NAT Gateway was deleted and the EIP released.

### 6. SSM interface endpoints allow private management

The EC2 instances were reachable through Session Manager without a public IPv4 address or SSH inbound rule. The SSM Agent initiated HTTPS connections to the interface endpoints.

### 7. Count and Block are different rule actions

- **Block** terminates a matching request with a blocked response (403 in this test).
- **Count** records a match but does not terminate the request by itself.

We demonstrated this by changing the same custom IP rule from Block to Count, verifying the backend page returned, and restoring Block.

### 8. Managed rule groups can be introduced in Count mode

The CRS rules were configured with individual rule actions overridden to Count. This is a useful initial observation mode, but a CRS-specific matching request was not performed in this run.

### 9. Default action matters

The created protection pack showed **Default action: Allow**. That allows requests that are not terminated by a matching rule. The custom IP rule is what blocks the selected test IP.

### 10. The current console uses Protection packs (web ACLs)

When repeating this lab, follow the current AWS WAF console wording. The lab used **Protection packs (web ACLs)** and **Create protection pack (web ACL)**. It did not use the older standalone Web ACL creation screen.

---

## 12. 🎓 Interview Questions

### Q1. What is AWS WAF?

AWS WAF is a web application firewall service that inspects incoming web requests and evaluates them against rules. It can allow, block, count, or apply other supported actions to requests.

### Q2. Why did you associate WAF with the ALB?

The ALB is the public entry point for the application. Associating WAF with it allows request inspection before requests are forwarded to the private backend EC2 instances.

### Q3. What is a Protection pack (web ACL)?

It is the current AWS WAF console workflow and resource configuration used to group web request rules and associate them with protected resources. In this lab, it was associated with a regional Application Load Balancer.

### Q4. What is an IP set?

An IP set is a reusable collection of IP addresses and CIDR ranges. We created `waf-lab-ip-set` and used it in a custom rule to match a client's source IPv4 address.

### Q5. What does `/32` mean in an IPv4 IP set?

`/32` represents one IPv4 address. It lets us target one test client address instead of a larger network range.

### Q6. What is the difference between Count and Block?

Block terminates a matching request. Count records the match but allows request evaluation to continue. We tested both actions by changing the IP rule and observing 403 versus the backend page.

### Q7. What is the AWS Managed Core Rule Set?

It is an AWS-maintained managed rule group designed to detect common web request threats and suspicious patterns. We configured the individual CRS rules to Count mode in this lab.

### Q8. Why are the backend EC2 instances private?

The ALB is the public entry point. The backends do not need public IP addresses because the ALB communicates with them over the VPC's private network.

### Q9. How did the ALB reach the backend instances?

The ALB listener forwards to `waf-backend-tg`. The ALB Security Group allows outbound TCP 80 to `waf-app-sg`, and the backend Security Group allows inbound TCP 80 only from `waf-alb-sg`.

### Q10. How did you manage the private EC2 instances without SSH?

We attached the `waf-ec2-ssm-role` IAM instance profile with `AmazonSSMManagedInstanceCore` and created private interface endpoints for SSM and SSMMessages. We then used Session Manager.

### Q11. Why did you create a temporary NAT Gateway?

The private Ubuntu instances needed to download Apache packages. The NAT Gateway provided temporary outbound Internet connectivity without assigning public IP addresses to the backend instances. We deleted it after installation and verification.

### Q12. What was the final private route table?

After NAT cleanup, `waf-private-rt` contained only `10.30.0.0/16 → local`. The private subnets had no default Internet route.

### Q13. How did you prove the WAF rule worked?

With the test client's public IPv4 address in `waf-lab-ip-set` and the custom rule set to Block, the ALB URL returned HTTP 403. After changing the rule to Count, the backend page returned. We then restored Block.

### Q14. Does a healthy target mean WAF is working?

No. Target health proves that the ALB can reach and health-check the backend. WAF behavior must be validated separately by associating the protection pack and testing requests against its rules.

---

## 13. 🗣️ How to Explain This Lab in an Interview

> I built a small AWS web application environment in the Mumbai Region using one VPC across two Availability Zones. I created two public subnets for an internet-facing Application Load Balancer and two private subnets for Ubuntu EC2 backend instances. Both backends ran Apache and were managed through AWS Systems Manager Session Manager, using an EC2 IAM role and private SSM interface endpoints instead of SSH.
>
> I configured Security Group chaining so the ALB accepted HTTP from the Internet and could send HTTP traffic to the backend Security Group, while the backends accepted port 80 only from the ALB Security Group. I used a temporary NAT Gateway to install Apache, then removed the temporary outbound rules and NAT route, deleted the NAT Gateway, and released its Elastic IP.
>
> I created an ALB target group with HTTP health checks on `/`, registered both private EC2 instances, and verified that both became Healthy and both unique Apache pages were served through the ALB DNS name.
>
> Finally, I created a regional AWS WAF Protection pack (web ACL), associated it with the ALB, created a regional IPv4 IP set, and added a custom IP-based rule. I verified that my test client received HTTP 403 when the rule action was Block. I changed the rule to Count and confirmed that the backend page was accessible again, then restored the rule to Block. I also added the AWS Managed Core Rule Set with its individual rules overridden to Count mode.

---

## 14. ⚡ Quick Revision Cheat Sheet

### Network

```text
Region: ap-south-1
VPC: waf-lab-vpc (10.30.0.0/16)
Public subnets: 10.30.1.0/24, 10.30.2.0/24
Private subnets: 10.30.11.0/24, 10.30.12.0/24
Public default route: 0.0.0.0/0 -> Internet Gateway
Final private route: 10.30.0.0/16 -> local only
```

### Backend

```text
Backend A: waf-backend-a, private, t3.micro, Apache :80
Backend B: waf-backend-b, private, t3.micro, Apache :80
IAM role: waf-ec2-ssm-role
Policy: AmazonSSMManagedInstanceCore
SSM endpoints: ssm + ssmmessages
```

### Security Groups

```text
waf-alb-sg:
  Inbound TCP 80 from 0.0.0.0/0
  Outbound TCP 80 to waf-app-sg

waf-app-sg:
  Inbound TCP 80 from waf-alb-sg
  Outbound TCP 443 to waf-ssm-endpoint-sg
  No SSH inbound

waf-ssm-endpoint-sg:
  Inbound TCP 443 from waf-app-sg
```

### ALB and WAF

```text
Target group: waf-backend-tg (HTTP :80, health path /)
ALB: waf-lab-alb (internet-facing, HTTP :80)
Protection pack: waf-networking-lab-protection
IP set: waf-lab-ip-set (Regional IPv4)
Custom rule: waf-lab-ip-block-rule (final action Block)
Managed rule group: AWS-AWSManagedRulesCommonRuleSet (Count)
Default action: Allow
```

### Test results

```text
IP rule Block -> HTTP 403
IP rule Count -> Backend page returned
Final IP rule -> Block
Both target group targets -> Healthy
Both Apache services -> active
```

---

## 15. 🧹 Cleanup

> **Important:** The lab implementation and WAF tests are complete, but do not assume that all AWS resources have been deleted. Before cleanup, save the documentation and screenshot evidence, then remove the remaining resources in dependency order. The temporary NAT Gateway and its Elastic IP were already deleted during the lab.

### 15.1 Record the final test evidence

Before deleting resources, retain:

- The protection pack name and rule configuration.
- The IP set configuration (do not publish your personal public IP).
- The ALB DNS and baseline test evidence.
- The HTTP 403 WAF block test.
- The Count-mode recovery test.
- The final rule action restored to Block.

### 15.2 Suggested resource deletion order

Use the AWS Console and delete **one resource at a time**. After each deletion, wait for the resource to reach its deleted/available state as appropriate, refresh the relevant console page, and confirm that no dependent resource remains. AWS may prevent deletion while a resource is still referenced; treat that message as a dependency check, not as a reason to force-delete or randomly remove related resources. Exact console labels can change.

1. **Preserve evidence and confirm scope:** save this document and the screenshots first. Confirm that `waf-networking-lab-protection` and the lab resources are the intended resources to remove. Do not delete shared resources that belong to another lab or workload.
2. **WAF protection pack and IP set:** remove the ALB association from `waf-networking-lab-protection` if the console requires disassociation before deletion. Delete the protection pack when no longer needed. Then delete `waf-lab-ip-set` only after confirming no remaining rule or web ACL references it.
3. **Application Load Balancer:** delete `waf-lab-alb` and wait for deletion to complete. Confirm it no longer appears in the Load Balancers list.
4. **Target Group:** delete `waf-backend-tg` after confirming the ALB listener/rule no longer references it and the ALB has been deleted.
5. **EC2 instances and storage:** terminate `waf-backend-a` and `waf-backend-b`. Before termination, decide whether any data must be retained. Confirm the 8 GiB gp3 root volumes are configured for deletion on termination; afterwards, inspect the EBS Volumes page and remove only leftover lab volumes that are unattached and no longer required.
6. **SSM interface endpoints:** after the backend instances are terminated and no longer need Systems Manager access, delete `waf-ssm-endpoint` and `waf-ssmmessages-endpoint`. Wait for endpoint deletion to complete and confirm their endpoint network interfaces are removed.
7. **Security Groups:** first check for remaining network interfaces, endpoints, load balancers, or other resources using the groups. Remove any remaining references/attachments in the owning resource. Then delete `waf-alb-sg`, `waf-app-sg`, and `waf-ssm-endpoint-sg`. If deletion is blocked, inspect the dependency named by AWS; do not delete an ENI manually if it is managed by another AWS service.
8. **IAM role and instance profile:** confirm no remaining EC2 instance uses `waf-ec2-ssm-role`. Remove the role from its instance profile as applicable, delete the instance profile if it was created only for this lab, detach `AmazonSSMManagedInstanceCore`, and delete `waf-ec2-ssm-role`. Follow the console's dependency order if it differs.
9. **Route tables:** identify the main route table and the custom `waf-public-rt` and `waf-private-rt`. Disassociate custom route tables from subnets before deleting them. Do not attempt to delete the VPC main route table; AWS manages the main association and it is removed with the VPC. Remove custom route tables only when no subnet associations or other dependencies remain.
10. **Internet Gateway:** confirm no route table or VPC dependency blocks removal, detach `waf-lab-igw` from `waf-lab-vpc`, then delete the IGW.
11. **Subnets:** delete Public Subnet A, Public Subnet B, Private Subnet A, and Private Subnet B only after their resources and managed network interfaces have been removed. If a subnet cannot be deleted, inspect the remaining ENIs/resources shown by AWS.
12. **VPC:** delete `waf-lab-vpc` only after all subnets, custom route tables, Security Groups (other than the VPC default group), endpoints, and the IGW have been removed.
13. **Final verification:** check EC2 instances and volumes, Load Balancers, Target Groups, VPC Endpoints, NAT Gateways, Elastic IPs, WAF Protection Packs/IP sets, and other related pages for leftovers.

The NAT Gateway created for the package installation phase was already deleted and its Elastic IP released. Confirm that state rather than trying to delete or release it a second time. Do not recreate or delete a NAT Gateway as part of this cleanup sequence.

### 15.3 Cost check

Potentially billable resources in this lab included EC2 instances, EBS volumes, the ALB, WAF resources, interface VPC endpoints, the temporary NAT Gateway, and the temporary public IPv4 address. The temporary NAT Gateway and EIP were removed during the implementation. The remaining resources can continue to incur charges until they are deleted.

Check AWS Billing / Cost Explorer after cleanup. Billing data can appear with a delay; deleting a resource does not necessarily remove charges already incurred.

---

## 16. ✅ Final Lab Result

The lab successfully demonstrated a private two-instance web application behind an internet-facing Application Load Balancer and protected by AWS WAF.

The most important validation was the direct WAF behavior test:

- With `waf-lab-ip-block-rule` set to **Block**, the test client received **HTTP 403 Forbidden**.
- With the same rule set to **Count**, the backend page was returned.
- The rule was restored to **Block** after the test.

The lab also verified SSM management of both private backends, Apache service operation, healthy ALB targets, and successful responses from both backend instances through the ALB.

**Architecture image:** The completed infrastructure architecture diagram is available at `architecture/AWS-WAF-and-Shield-Architecture.png` and is embedded in Section 4.

---

## 📸 Screenshot Evidence

The screenshot numbers continue from the repository's existing screenshot sequence. The newest pre-lab screenshot was 246, so this lab uses **247–287**. The references below are the lab evidence files; screenshots uploaded only as console-reference images during troubleshooting are not included.

### VPC, routing, NAT, Security Groups and IAM

![WAF VPC resource map](../screenshots/247-waf-vpc-resource-map.png)

![WAF public route table routes](../screenshots/248-waf-public-route-table-routes.png)

![WAF private route table routes](../screenshots/249-waf-private-route-table-routes.png)

![WAF NAT Gateway and Elastic IP](../screenshots/250-waf-nat-gateway-elastic-ip.png)

![WAF ALB Security Group inbound rules](../screenshots/251-waf-alb-sg-inbound-rules.png)

![WAF ALB Security Group outbound rules](../screenshots/251-waf-alb-sg-outbound-rules.png)

![WAF app Security Group inbound rules](../screenshots/252-waf-app-sg-inbound-rules.png)

![WAF app Security Group outbound rules](../screenshots/252-waf-app-sg-outbound-rules.png)

![WAF SSM endpoint Security Group inbound rules](../screenshots/253-waf-ssm-endpoint-sg-inbound-rules.png)

![WAF SSM endpoint Security Group outbound rules](../screenshots/253-waf-ssm-endpoint-sg-outbound-rules.png)

![WAF EC2 SSM role permissions](../screenshots/254-waf-ec2-ssm-role-permissions.png)

![WAF EC2 SSM role trust relationship](../screenshots/254-waf-ec2-ssm-role-trust-relationship.png)

![WAF SSM interface endpoint](../screenshots/255-waf-ssm-interface-endpoint.png)

![WAF SSMMessages interface endpoint](../screenshots/256-waf-ssmmessages-interface-endpoint.png)

### Backend EC2 instances and Apache verification

![Backend A network configuration](../screenshots/257-waf-backend-a-network-configuration.png)

![Backend A IAM instance profile](../screenshots/258-waf-backend-a-iam-instance-profile.png)

![Backend A user data](../screenshots/259-waf-backend-a-user-data.png)

![Backend A launched](../screenshots/260-waf-backend-a-instance-launched.png)

![Backend A SSM online](../screenshots/261-waf-backend-a-ssm-online.png)

![Backend B network configuration](../screenshots/262-waf-backend-b-network-configuration.png)

![Backend B IAM instance profile](../screenshots/263-waf-backend-b-iam-instance-profile.png)

![Backend B user data](../screenshots/264-waf-backend-b-user-data.png)

![Backend B launched](../screenshots/265-waf-backend-b-instance-launched.png)

![Backend B SSM online](../screenshots/266-waf-backend-b-ssm-online.png)

![Backend A Apache verification](../screenshots/267-waf-backend-a-apache-verification.png)

![Backend B Apache verification](../screenshots/268-waf-backend-b-apache-verification.png)

### Temporary NAT removal and final private routing

![WAF app Security Group final outbound rules](../screenshots/269-waf-app-sg-final-outbound-rules.png)

![WAF private route table after NAT removal](../screenshots/270-waf-private-route-table-after-nat-route-removal.png)

![WAF temporary NAT Gateway deleted](../screenshots/271-waf-temporary-nat-gateway-deleted.png)

![WAF temporary NAT Elastic IP released](../screenshots/272-waf-temporary-nat-elastic-ip-released.png)

### Application Load Balancer

![WAF ALB basic network configuration](../screenshots/273-waf-alb-basic-network-configuration.png)

![WAF ALB Security Group selection](../screenshots/274-waf-alb-security-group-selection.png)

![WAF target group basic and health check configuration](../screenshots/275-waf-target-group-basic-health-check-config.png)

![WAF target group registered backends](../screenshots/276-waf-target-group-registered-backends.png)

![WAF ALB HTTP listener and target group](../screenshots/277-waf-alb-http-listener-target-group.png)

![WAF ALB created](../screenshots/278-waf-alb-created.png)

![WAF ALB target health](../screenshots/279-waf-alb-target-health.png)

![WAF ALB baseline HTTP test showing both backend responses](../screenshots/280-waf-alb-baseline-http-test.png)

### AWS WAF Protection Pack and tests

> **Public-repository privacy check:** Screenshot 282 was captured while the IP set contained the test client's public IPv4 address. Before uploading it to this public repository, redact the address in the image or replace it with a sanitized copy. The Markdown intentionally uses `YOUR_PUBLIC_IPV4/32` and does not publish the address.

![WAF Protection Pack ALB selection](../screenshots/281-waf-protection-pack-alb-selection.png)

![WAF IP set created](../screenshots/282-waf-ip-set-created.png)

![WAF Protection Pack rule review](../screenshots/283-waf-protection-pack-rule-review.png)

![WAF Protection Pack created](../screenshots/284-waf-protection-pack-created.png)

![WAF IP blocking test returning 403](../screenshots/285-waf-ip-blocking-403-test.png)

![WAF IP rule Count mode restoring access](../screenshots/286-waf-ip-allow-after-count-mode.png)

![WAF IP block rule restored to Block](../screenshots/287-waf-ip-block-rule-restored-to-block.png)

---

## ⚠️ Lab Scope and Notes

- This is an educational AWS Console lab, not a production-ready reference architecture.
- The lab uses HTTP only. HTTPS/TLS, ACM certificates, custom DNS, and redirects were outside scope.
- The public test IP is deliberately not stored in this public document. Use your own current public IPv4 address when recreating the IP set.
- The console showed the Protection Pack's default action as Allow after creation; the creation wizard did not expose that setting in the view used during this run.
- CRS was configured with individual rule actions overridden to Count, but no dedicated CRS matching request was executed during the recorded test sequence.
- Sampled request settings and full WAF logging were not fully verified as enabled. Full logging was left unconfigured in the creation workflow.
- The complete infrastructure architecture diagram is included in Section 4 and referenced in the root README.md.
