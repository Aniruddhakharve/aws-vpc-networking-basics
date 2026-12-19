# AWS VPC Networking Fundamentals

A hands-on AWS networking project demonstrating the design, implementation, and validation of Amazon VPC networking and security concepts, including public and private subnets, Internet Gateway, route tables, NAT Gateway, EC2, Security Groups, EC2 User Data, Application Load Balancers, Network Load Balancers, Target Groups, AWS WAF and Shield, VPC Peering, AWS Transit Gateway, Transit Gateway Cross-Region Peering, VPC Endpoints, VPC Flow Logs, and AWS Gateway Load Balancer (GWLB) with a separate security VPC and Linux inspection appliance.

---

## 🏗️ Foundational VPC + EC2 + ALB Lab Architecture

![AWS VPC, EC2 and Application Load Balancer Architecture](architecture/AWS-VPC-EC2-ALB-Architecture.png)

### Foundational Architecture Overview

This diagram and overview describe the project's **original foundational VPC, EC2, and Application Load Balancer lab**. Later sections document additional networking labs and extensions, including VPC Endpoints, VPC Flow Logs, VPC Peering, Transit Gateway, Network Load Balancer, Gateway Load Balancer, and AWS WAF and Shield.

The foundational network is deployed in the **Asia Pacific (Mumbai) `ap-south-1`** AWS Region.

The architecture includes:

- One custom VPC — `31.0.0.0/16`
- One public subnet in `ap-south-1a`
- One private subnet in `ap-south-1b`
- One Internet Gateway
- One public route table
- One private route table
- One NAT Gateway
- Two public EC2 instances
- One private EC2 instance
- Security Groups
- EC2 User Data
- Apache web servers
- One internet-facing Application Load Balancer
- Target Groups

The public subnet uses a default route to the Internet Gateway.

The private subnet uses a default route to the NAT Gateway for outbound Internet connectivity.

The private EC2 instance does not have a public IPv4 address and was accessed through the public EC2 instance using its private IPv4 address.

The Application Load Balancer provides an internet-facing entry point and forwards HTTP traffic to healthy backend EC2 instances registered with the Target Group.

### Additional Networking Labs

The foundational VPC architecture was extended through separate hands-on labs for VPC Endpoints, VPC Peering, Transit Gateway, Transit Gateway Cross-Region Peering, VPC Flow Logs, Network Load Balancer, Gateway Load Balancer, and AWS WAF and Shield. Each extension is documented in its own lab section below and linked from the [Hands-On Labs](#-hands-on-labs) index.

For the full VPC Endpoint implementation, architecture, endpoint types, routing, validation, and screenshots, see [Lab 13 — VPC Endpoint](docs/13-vpc-endpoint.md).
---

### VPC Peering Extension

A separate VPC Peering lab was implemented between:

- Mumbai — `ap-south-1`
- N. Virginia — `us-east-1`

The Mumbai VPC uses:

```text
31.0.0.0/16
```

The N. Virginia VPC uses:

```text
41.0.0.0/16
```

The two VPCs were connected using a VPC Peering connection.

Private IPv4 connectivity was tested between EC2 instances in both VPCs.

![AWS VPC Peering Architecture](architecture/AWS-VPC-Peering-Architecture.png)

### Transit Gateway Extension

A separate Transit Gateway lab was implemented to connect three VPCs through a centralized AWS Transit Gateway.

The three VPCs are:

```text
AWS Course VPC
31.0.0.0/16

Demo Course VPC
71.0.0.0/16

Redshift VPC
10.0.0.0/16
```

Each VPC was connected to the Transit Gateway using a dedicated VPC attachment.

The required remote VPC routes were then configured in the VPC route tables.

![AWS Transit Gateway Architecture](architecture/AWS-VPC-Transit-Gateway-Architecture.png)

### Transit Gateway Cross-Region Peering Extension

A separate cross-region Transit Gateway Peering lab was implemented between two VPCs located in different AWS Regions.

The practical used:

- Mumbai — `ap-south-1`
- N. Virginia — `us-east-1`

The Mumbai VPC uses:

```text
31.0.0.0/16
```

The N. Virginia VPC uses:

```text
41.0.0.0/16
```

Each region contains its own Transit Gateway.

The two regional Transit Gateways are connected using a **Transit Gateway Peering Attachment**.

Mumbai acts as the **requester** and N. Virginia acts as the **accepter**.

![AWS VPC Transit Gateway Cross-Region Peering Architecture](architecture/AWS-VPC-Transit-Gateway-Cross-Region-Peering-Architecture.png)

### VPC Endpoint Extension

A separate **VPC Endpoint** lab was implemented using the existing Mumbai VPC to provide private connectivity from EC2 instances to supported AWS services.

The lab uses:

- VPC — `31.0.0.0/16`
- Public Subnet
- Private Subnet
- Public EC2
- Private EC2
- S3 Gateway VPC Endpoint
- SSM Interface VPC Endpoint
- SSMMessages Interface VPC Endpoint
- STS Interface VPC Endpoint
- EC2 IAM Role

The private EC2 instance was intentionally configured without a public IPv4 address and without a NAT Gateway route.

The S3 Gateway Endpoint provides private connectivity to Amazon S3 through the route table, while the Interface Endpoints provide private connectivity to Systems Manager, SSMMessages, and STS.

The final architecture was:

```text
                              AWS Cloud
                                   |
                     ┌──────────────┴──────────────┐
                     |       VPC 31.0.0.0/16       |
                     |                             |
           ┌─────────┴──────────┐       ┌──────────┴─────────┐
           |    Public Subnet   |       |   Private Subnet   |
           |                    |       |                    |
           |     Public EC2     |       |    Private EC2     |
           |                    |       |                    |
           |     IAM Role       |       |     IAM Role       |
           └─────────┬──────────┘       └──────────┬─────────┘
                     |                             |
                Internet                      VPC Endpoints
                Gateway                           |
                     |                    ┌────────┼────────┐
                 Internet                 |        |        |
                                         S3       SSM     STS
                                      Gateway   Interface Interface
                                      Endpoint   Endpoint Endpoint
                                         |        |        |
                                         ▼        ▼        ▼
                                        S3   Systems Manager  STS
```

The private EC2 successfully accessed S3 using:

```bash
aws s3 ls
```

while general Internet connectivity was intentionally blocked.

The private EC2 was also accessed using Systems Manager Session Manager through the SSM and SSMMessages Interface Endpoints.

![AWS VPC Endpoint Architecture](architecture/AWS-VPC-Endpoint-Architecture.png)

### VPC Flow Logs Extension

A separate **VPC Flow Logs** lab was implemented to capture network traffic metadata from the VPC and deliver the records to **Amazon CloudWatch Logs**.

The lab used:

- VPC — `12.0.0.0/16`
- Public Subnet — `12.0.1.0/24`
- Private Subnet — `12.0.2.0/24`
- EC2 instance in the public subnet
- EC2 network interface — `eni-<lab-specific-id>`
- CloudWatch Log Group — `/vpc/flow-logs`
- IAM Role — `VPCFlowLogs-CloudWatch-Role`
- IAM Policy — `VPCFlowLogs-CloudWatch-Policy`
- VPC Flow Log — `VPCFlowLogs-to-CloudWatch`

The Flow Log was configured with:

```text
Traffic type   : All
Aggregation    : 1 minute
Destination    : CloudWatch Logs
Log Group      : /vpc/flow-logs
```

Traffic was generated from the EC2 instance and the resulting flow records were inspected in CloudWatch Logs.

A captured record included a `REJECT` action, demonstrating how VPC Flow Logs can provide traffic metadata for network troubleshooting and visibility.

[View VPC Flow Logs implementation →](docs/14-vpc-flow-logs.md)

### Network Load Balancer Extension

A separate **Network Load Balancer (NLB)** lab was implemented using the existing Mumbai VPC. The lab demonstrates network-level load balancing using TCP traffic and two EC2 backend servers running Apache.

The lab uses:

- VPC — `31.0.0.0/16`
- Public Subnet — `31.0.1.0/24`
- Availability Zone — `ap-south-1a`
- EC2 — `NLB-Server-1`
- EC2 — `NLB-Server-2`
- Target Group — `NLB-Target-Group`
- Network Load Balancer — `NLB-Lab`
- Scheme — Internet-facing
- Listener — TCP `:80`
- Target Group Protocol — TCP `:80`
- Health Check — HTTP `/`

The two EC2 instances run Apache on port `80` and return different responses so the backend receiving NLB traffic can be identified during testing.

The final NLB architecture was:

```text
                         Internet
                            |
                            | TCP :80
                            v
                  +---------------------+
                  |      NLB-Lab        |
                  | Internet-facing     |
                  | Network Load        |
                  | Balancer            |
                  +----------+----------+
                             |
                             | TCP :80
                             v
                  +---------------------+
                  |  NLB-Target-Group   |
                  |       TCP :80       |
                  +----------+----------+
                             |
                       +-----+-----+
                       |           |
                       v           v
                NLB-Server-1  NLB-Server-2
                   Apache        Apache
                    :80           :80

                  Public Subnet
                   31.0.1.0/24
```

![AWS Network Load Balancer Architecture](architecture/AWS-VPC-Network-Load-Balancer-Architecture.png)

[View Network Load Balancer implementation →](docs/15-network-load-balancer.md)

### Gateway Load Balancer Extension

A separate **AWS Gateway Load Balancer (GWLB)** lab was implemented using two dedicated VPCs in the Mumbai Region. The application VPC contains a private EC2 instance, while the security VPC hosts the GWLB and a private Linux appliance running the AWS GWLB Tunnel Handler (`gwlbtun`).

The two VPCs are connected through a **Gateway Load Balancer Endpoint (GWLBe)** and a **PrivateLink endpoint service**. No VPC Peering connection is used.

The lab uses:

- Application VPC — `10.10.0.0/16`
- Security VPC — `10.20.0.0/16`
- Region — `ap-south-1`
- Availability Zone — `ap-south-1a`
- Application EC2 — `app_ec2` in `app_private_subnet`
- Security appliance — `security_appliance_ec2` in `security_private_subnet`
- Gateway Load Balancer — `security_gwlb`
- Target Group — `security_gwlb_target_group`
- Endpoint Service — `security_endpoint_service`
- Consumer Endpoint — `app_gwlb_endpoint`
- GENEVE traffic — UDP `6081`
- Appliance health check — TCP `80`
- Tunnel handler — AWS `gwlbtun` v3.3

The application route tables steer both outbound traffic and return traffic through the GWLB inspection path. The return route `10.10.2.0/24 → app_gwlb_endpoint` in `app_public_rt` is especially important because it is more specific than the VPC local route.

#### GWLB Architecture

![AWS Gateway Load Balancer Architecture](architecture/AWS-VPC-Gateway-Load-Balancer-Architecture.png)

#### Outbound and Return Packet Flow

![AWS GWLB Outbound and Return Packet Flow](architecture/AWS-GWLB-Outbound-and-Return-Packet-Flow.png)

The appliance receives GENEVE packets on `ens5`. `gwlbtun` decapsulates the original packets onto the GWI interface, and a Linux `tc` pass-through rule redirects them toward GWO so the handler can return the traffic through GWLB.

The completed lab validated:

- GENEVE packets on the appliance interface.
- Decapsulated packets on GWI and returned packets on GWO.
- Successful outbound HTTPS from the application EC2 (`HTTP/2 200`).
- Return traffic passing through the appliance.
- A temporary Linux `tc` filter dropping selected TCP/443 traffic from the application EC2; removing the filter restored HTTPS connectivity.

This is a **single-AZ learning lab with one appliance**. The pass-through path and temporary packet-drop test demonstrate packet handling and basic filtering; they do not make the Ubuntu appliance a full production firewall or provide multi-AZ high availability.

[View Gateway Load Balancer implementation →](docs/16-gateway-load-balancer.md)

### AWS WAF and Shield Extension

A separate **AWS WAF and Shield** lab was implemented in the Mumbai Region (`ap-south-1`). It uses a dedicated VPC with an internet-facing, Multi-AZ Application Load Balancer and two private Ubuntu EC2 backend servers.

The lab uses:

- VPC — `waf-lab-vpc` (`10.30.0.0/16`)
- Availability Zones — `ap-south-1a` and `ap-south-1b`
- Public subnets — `10.30.1.0/24` and `10.30.2.0/24`
- Private subnets — `10.30.11.0/24` and `10.30.12.0/24`
- Internet Gateway — `waf-lab-igw`
- Public route table — `waf-public-rt`
- Final private route table — `waf-private-rt` (VPC local route only)
- Application Load Balancer — `waf-lab-alb` (internet-facing, IPv4, HTTP :80)
- Target Group — `waf-backend-tg` (HTTP :80, health check `/`, success code `200`)
- Private backends — `waf-backend-a` and `waf-backend-b` (Ubuntu 24.04 LTS, `t3.micro`, Apache :80)
- Regional AWS WAF Protection Pack — `waf-networking-lab-protection`
- Regional IPv4 IP set — `waf-lab-ip-set`
- Custom IP rule — `waf-lab-ip-block-rule` (final action: Block)
- AWS Managed Core Rule Set — individual rule actions overridden to Count
- SSM and SSMMessages Interface VPC Endpoints for private EC2 management

The WAF Protection Pack is **associated with the ALB**. It is not a separately deployed network appliance or an additional network hop. The custom IP rule was tested in Block mode (HTTP `403 Forbidden`), changed to Count mode to verify that backend access returned, and then restored to Block.

Both private backends were managed through AWS Systems Manager Session Manager without public IPv4 addresses or inbound SSH. The two SSM interface endpoint services were deployed in both private subnets, giving four endpoint ENIs across the two Availability Zones.

A NAT Gateway and Elastic IP were used temporarily for Apache package installation, then deleted and released. They are not part of the final architecture. AWS Shield Standard is automatically available; Shield Advanced was not subscribed to or separately configured in this lab.

![AWS WAF and Shield Lab Complete Infrastructure Architecture](architecture/AWS-WAF-and-Shield-Architecture.png)

[View AWS WAF and Shield implementation →](docs/17-aws-waf-and-shield.md)

---

## 🎯 Project Objectives

The objective of this project is to gain hands-on experience with:

- Amazon VPC architecture
- IPv4 CIDR addressing
- Public and private subnet design
- Availability Zones
- Internet Gateways
- AWS route tables
- Local VPC routing
- Default routes
- Longest prefix matching
- Subnet-to-route-table associations
- NAT Gateway configuration
- Private subnet outbound Internet connectivity
- Public and private EC2 deployment
- Public and private IPv4 addressing
- SSH connectivity
- Accessing private resources through a public instance
- Network connectivity testing
- AWS VPC Resource Map
- AWS Security Groups
- Security Group inbound and outbound rules
- HTTP access on TCP port `80`
- SSH access on TCP port `22`
- EC2 User Data
- Automated Apache installation
- Automated server initialization using Bash
- HTTP validation using `curl`
- Application Load Balancers
- Target Groups
- EC2 target registration
- ALB listeners
- ALB security groups
- Target health checks
- Healthy and unhealthy targets
- Load balancing across multiple EC2 instances
- ALB DNS names
- Backend response validation
- AWS WAF Protection Packs (web ACLs) and Regional ALB association
- Regional AWS WAF association with an Application Load Balancer
- IPv4 IP sets and `/32` source-IP matching
- Custom WAF rules with Block and Count actions
- AWS Managed Core Rule Set with rule actions overridden to Count
- HTTP `403 Forbidden` validation for blocked requests
- AWS Shield Standard vs. Shield Advanced
- Network Load Balancers
- Gateway Load Balancers (GWLB)
- Gateway Load Balancer Endpoints (GWLBe)
- AWS PrivateLink endpoint services
- GENEVE encapsulation and UDP port `6081`
- GWLB appliance health checks
- Linux GWLB Tunnel Handler (`gwlbtun`)
- GWI and GWO tunnel interfaces
- Linux Traffic Control (`tc`) pass-through and packet filtering
- Outbound and return-path inspection routing
- NLB listeners
- NLB target groups
- TCP load balancing
- NLB health checks
- Internet-facing NLBs
- NLB DNS names
- Backend response validation through NLB
- VPC Peering
- Cross-region VPC connectivity
- VPC Peering requester and accepter concepts
- VPC Peering connection states
- Cross-region private IPv4 communication
- Route-table configuration for VPC Peering
- Bidirectional VPC Peering connectivity
- VPC Peering limitations
- Non-transitive VPC routing
- AWS Transit Gateway
- Transit Gateway VPC attachments
- Centralized connectivity between multiple VPCs
- Transit Gateway route-table configuration
- Private IPv4 communication through Transit Gateway
- Transit Gateway connectivity validation
- Negative connectivity testing
- Transit Gateway routing dependencies
- Transit Gateway Peering
- Cross-region Transit Gateway connectivity
- Transit Gateway requester and accepter concepts
- Transit Gateway Peering connection states
- Cross-region Transit Gateway route configuration
- Bidirectional private connectivity through Transit Gateway Peering
- VPC Peering vs. Transit Gateway architecture
- VPC Endpoints
- Gateway VPC Endpoints
- Interface VPC Endpoints
- S3 Gateway Endpoint
- S3 private connectivity from a private EC2
- Route-table integration with Gateway Endpoints
- Systems Manager Session Manager
- SSM and SSMMessages Interface Endpoints
- STS Interface Endpoint
- EC2 IAM Roles
- Temporary IAM credentials
- IAM permissions vs. network connectivity
- VPC Endpoint security groups
- Private AWS service access without general Internet connectivity
- Negative testing for private service connectivity
- VPC Flow Logs
- VPC Flow Logs record fields
- Elastic Network Interface correlation
- CloudWatch Logs integration
- Flow Log `ACCEPT` and `REJECT` actions
- Network traffic visibility and troubleshooting

---

## 📚 Topics Covered

This project covers the following AWS networking topics:

### 1. VPC Fundamentals

- VPC creation
- IPv4 CIDR blocks
- VPC configuration
- Availability Zones
- Default VPC concepts
- Custom VPC concepts
- VPC Resource Map

### 2. Subnets

- Public subnets
- Private subnets
- Subnet CIDR ranges
- Availability Zone placement
- Public vs. private subnet concepts
- Subnet route-table association

### 3. Internet Gateway

- Internet Gateway creation
- VPC attachment
- Public subnet routing
- Internet connectivity

### 4. Route Tables

- Main route table
- Custom route tables
- Local routes
- Default routes
- Route-table associations
- Longest prefix matching
- Internet Gateway routes
- NAT Gateway routes
- VPC Peering routes
- Transit Gateway routes
- VPC Endpoint routes

### 5. NAT Gateway

- NAT Gateway creation
- Elastic IP association
- Public subnet placement
- Private subnet default route
- Outbound Internet connectivity
- NAT Gateway architecture

### 6. EC2 in VPC

- EC2 deployment
- Public IPv4 addresses
- Private IPv4 addresses
- Network interfaces
- Security Groups
- SSH connectivity
- Public and private instance communication

### 7. EC2 User Data

- User Data scripts
- Instance bootstrapping
- Automated Apache installation
- Automated package installation
- Automated service startup
- HTTP validation

### 8. Security Groups

- Stateful firewall behavior
- Inbound rules
- Outbound rules
- SSH port `22`
- HTTP port `80`
- Security Group association
- Security Group vs. route table behavior

### 9. Application Load Balancer

- Internet-facing ALB
- ALB Security Groups
- Listeners
- Target Groups
- EC2 target registration
- Health checks
- Healthy and unhealthy targets
- Load balancing
- ALB DNS names

### 10. VPC Peering

- Cross-region VPC Peering
- Requester and accepter
- Peering connection states
- VPC route-table configuration
- Private IPv4 connectivity
- Bidirectional communication
- Non-transitive routing

### 11. Transit Gateway

- Transit Gateway creation
- VPC attachments
- Transit Gateway route tables
- Centralized VPC connectivity
- Remote VPC routes
- Private IPv4 communication
- Connectivity testing
- Negative testing

### 12. Transit Gateway Cross-Region Peering

- Regional Transit Gateways
- Transit Gateway Peering Attachment
- Requester and accepter
- Cross-region connectivity
- VPC attachments
- Remote VPC routes
- Bidirectional private communication
- Connectivity validation

### 13. VPC Endpoints

- VPC Endpoint concepts
- Gateway Endpoints
- Interface Endpoints
- S3 Gateway Endpoint
- SSM Interface Endpoint
- SSMMessages Interface Endpoint
- STS Interface Endpoint
- IAM Roles
- Private AWS service access
- Systems Manager Session Manager
- Negative Internet connectivity testing

### 14. VPC Flow Logs

- VPC Flow Logs
- Traffic metadata
- Flow Log filters
- CloudWatch Logs destination
- IAM permissions
- Flow Log record fields

### 15. Network Load Balancer

- Network Load Balancer concepts
- Layer 4 load balancing
- TCP listeners
- NLB target groups
- EC2 target registration
- NLB health checks
- Healthy and unhealthy targets
- Internet-facing NLB
- NLB DNS name
- Backend response validation
- ENI correlation
- `ACCEPT` and `REJECT`
- Network troubleshooting

### 16. Gateway Load Balancer

- Gateway Load Balancer concepts and use cases
- Consumer VPC and provider/security VPC design
- Gateway Load Balancer Endpoint (GWLBe)
- PrivateLink endpoint service and endpoint acceptance
- GENEVE encapsulation over UDP `6081`
- GWLB target groups and TCP `80` health checks
- AWS GWLB Tunnel Handler (`gwlbtun`) v3.3
- Dynamic GWI and GWO tunnel interfaces
- Linux `tc` ingress pass-through
- Outbound and return traffic inspection
- Longest-prefix matching for the return route
- Packet capture using `tcpdump`
- HTTPS connectivity validation using `curl`
- Temporary TCP/443 packet-drop test using `tc`

### 17. AWS WAF and Shield

- AWS WAF Protection Packs (web ACLs)
- Regional web ACL scope and ALB association
- AWS WAF request inspection and rule evaluation
- IPv4 IP sets and `/32` source-IP matching
- Custom IP-based WAF rules
- Block and Count rule actions
- HTTP `403 Forbidden` validation
- AWS Managed Core Rule Set
- Managed rule action overrides to Count
- AWS WAF vs. AWS Shield responsibilities
- Shield Standard vs. Shield Advanced
- Multi-AZ ALB protection with private EC2 backends
- Private EC2 management using SSM Interface Endpoints

---

## 🗂️ Repository Structure

```text
aws-vpc-networking-basics/
│
├── architecture/
│   ├── AWS-VPC-EC2-ALB-Architecture.png
│   ├── AWS-VPC-EC2-NAT-Gateway-Architecture.png
│   ├── AWS-VPC-Peering-Architecture.png
│   ├── AWS-VPC-Subnet-Routing-Architecture.png
│   ├── AWS-VPC-Transit-Gateway-Architecture.png
│   ├── AWS-VPC-Transit-Gateway-Cross-Region-Peering-Architecture.png
│   ├── AWS-VPC-Endpoint-Architecture.png
│   ├── AWS-VPC-Network-Load-Balancer-Architecture.png
│   ├── AWS-VPC-Gateway-Load-Balancer-Architecture.png
│   ├── AWS-GWLB-Outbound-and-Return-Packet-Flow.png
│   └── AWS-WAF-and-Shield-Architecture.png
│
├── docs/
│   ├── 01-vpc.md
│   ├── 02-subnets.md
│   ├── 03-internet-gateway.md
│   ├── 04-route-tables.md
│   ├── 05-nat-gateway.md
│   ├── 06-ec2-in-vpc.md
│   ├── 07-ec2-user-data.md
│   ├── 08-security-groups.md
│   ├── 09-application-load-balancer.md
│   ├── 10-vpc-peering.md
│   ├── 11-transit-gateway.md
│   ├── 12-transit-gateway-cross-region-peering.md
│   ├── 13-vpc-endpoint.md
│   ├── 14-vpc-flow-logs.md
│   ├── 15-network-load-balancer.md
│   ├── 16-gateway-load-balancer.md
│   └── 17-aws-waf-and-shield.md
│
├── screenshots/
│   ├── 01-vpc-created.png
│   ├── 02-vpc-details.png
│   ├── 03-subnet-created.png
│   ├── 04-subnet-details.png
│   ├── 05-internet-gateway-created.png
│   ├── 06-internet-gateway-attached.png
│   ├── 07-route-table-created.png
│   ├── 08-public-route-table-route.png
│   ├── 09-private-route-table-route.png
│   ├── 10-route-table-association.png
│   ├── 11-nat-gateway-configuration.png
│   ├── 12-nat-gateway-created.png
│   ├── 13-private-route-table-nat-route.png
│   ├── 14-ec2-configuration.png
│   ├── 15-ec2-running.png
│   ├── ...
│   ├── 162-s3-gateway-endpoint-configuration.png
│   ├── 163-s3-gateway-endpoint-created.png
│   ├── 164-public-route-table-s3-endpoint.png
│   ├── 165-private-route-table-s3-endpoint.png
│   ├── 166-ec2-s3-list-buckets-iam-policy.png
│   ├── 167-ec2-s3-vpc-endpoint-role.png
│   ├── 168-ec2-s3-vpc-endpoint-role-created.png
│   ├── 169-ec2-role-s3-ssm-permissions.png
│   ├── 170-public-ec2-configuration.png
│   ├── 171-public-ec2-running.png
│   ├── 172-private-ec2-configuration.png
│   ├── 173-private-ec2-running.png
│   ├── 174-ssm-interface-endpoint-configuration.png
│   ├── 175-ssm-interface-endpoint-created.png
│   ├── 176-ssmmessages-interface-endpoint-configuration.png
│   ├── 177-ssmmessages-interface-endpoint-created.png
│   ├── 178-private-ec2-ssm-managed-node.png
│   ├── 179-private-ec2-session-manager.png
│   ├── 180-private-ec2-iam-role-verification.png
│   ├── 181-private-ec2-s3-list-success.png
│   ├── 182-sts-interface-endpoint-configuration.png
│   ├── 183-sts-interface-endpoint-created.png
│   ├── 184-private-ec2-iam-role-verification.png
│   ├── 185-private-ec2-s3-list-success.png
│   ├── 186-private-ec2-iam-role-credential-source.png
│   ├── 187-private-ec2-internet-access-blocked.png
│   ├── 188-vpc-endpoints-final.png
│   ├── 189-public-ec2-s3-list-success.png
│   ├── 190-vpc-flow-logs-iam-policy-json.png
│   ├── 191-vpc-flow-logs-iam-policy-created.png
│   ├── 192-vpc-flow-logs-iam-role-trust-policy.png
│   ├── 193-vpc-flow-logs-iam-role-created.png
│   ├── 194-vpc-flow-logs-iam-role-permissions.png
│   ├── 195-vpc-flow-logs-cloudwatch-log-group-configuration.png
│   ├── 196-vpc-flow-logs-cloudwatch-log-group-created.png
│   ├── 197-vpc-flow-logs-configuration.png
│   ├── 198-vpc-flow-log-created.png
│   ├── 199-vpc-flow-logs-ec2-configuration.png
│   ├── 200-vpc-flow-logs-ec2-running.png
│   ├── 201-vpc-flow-logs-ec2-eni.png
│   ├── 202-vpc-flow-logs-traffic-generation.png
│   ├── 203-vpc-flow-logs-log-stream.png
│   ├── 204-vpc-flow-logs-records.png
│   ├── 205-nlb-vpc.png
│   ├── 206-nlb-server-1-configuration.png
│   ├── 207-nlb-server-1-user-data.png
│   ├── 208-nlb-server-1-running.png
│   ├── 209-nlb-server-1-apache-test.png
│   ├── 210-nlb-server-2-configuration.png
│   ├── 211-nlb-server-2-user-data.png
│   ├── 212-nlb-server-2-running.png
│   ├── 213-nlb-server-2-apache-test.png
│   ├── 214-nlb-target-group-configuration.png
│   ├── 215-nlb-target-group-targets.png
│   ├── 216-nlb-target-group-created.png
│   ├── 217-nlb-targets-healthy.png
│   ├── 218-nlb-network-mapping.png
│   ├── 219-nlb-listener-and-routing.png
│   ├── 220-nlb-provisioning.png
│   ├── 221-nlb-active.png
│   ├── 222-nlb-first-request.png
│   ├── 223-nlb-second-backend-response.png
│   ├── 224-application_vpc_created.png
│   ├── 225-security_vpc_created.png
│   ├── 226-application_vpc_subnets.png
│   ├── 227-security_vpc_subnets.png
│   ├── 228-application_route_tables_associations.png
│   ├── 229-security_route_tables_associations.png
│   ├── 230-application_nat_gateway_available.png
│   ├── 231-security_nat_gateway_available.png
│   ├── 232-app_ssm_endpoints_available.png
│   ├── 233-security_ssm_endpoints_available.png
│   ├── 234-private_ec2_instances_ssm_managed.png
│   ├── 235-security_appliance_gwlbtun_healthy.png
│   ├── 236-security_gwlb_target_healthy.png
│   ├── 237-security_gwlb_active_listener.png
│   ├── 238-security_endpoint_service_available.png
│   ├── 239-app_gwlb_endpoint_accepted.png
│   ├── 240-final_application_route_tables.png
│   ├── 241-gwlb_geneve_outer_packets.png
│   ├── 242-gwlb_gwi_decapsulated_packets.png
│   ├── 243-gwlb_gwo_reencapsulated_packets.png
│   ├── 244-app_ec2_outbound_https_success.png
│   ├── 245-gwlb_return_path_verified.png
│   ├── 246-security_appliance_firewall_block_test.png
│   ├── 247-waf-vpc-resource-map.png
│   ├── 248-waf-public-route-table-routes.png
│   ├── 249-waf-private-route-table-routes.png
│   ├── 250-waf-nat-gateway-elastic-ip.png
│   ├── 251-waf-alb-sg-inbound-rules.png
│   ├── 251-waf-alb-sg-outbound-rules.png
│   ├── 252-waf-app-sg-inbound-rules.png
│   ├── 252-waf-app-sg-outbound-rules.png
│   ├── 253-waf-ssm-endpoint-sg-inbound-rules.png
│   ├── 253-waf-ssm-endpoint-sg-outbound-rules.png
│   ├── 254-waf-ec2-ssm-role-permissions.png
│   ├── 254-waf-ec2-ssm-role-trust-relationship.png
│   ├── 255-waf-ssm-interface-endpoint.png
│   ├── 256-waf-ssmmessages-interface-endpoint.png
│   ├── 257-waf-backend-a-network-configuration.png
│   ├── 258-waf-backend-a-iam-instance-profile.png
│   ├── 259-waf-backend-a-user-data.png
│   ├── 260-waf-backend-a-instance-launched.png
│   ├── 261-waf-backend-a-ssm-online.png
│   ├── 262-waf-backend-b-network-configuration.png
│   ├── 263-waf-backend-b-iam-instance-profile.png
│   ├── 264-waf-backend-b-user-data.png
│   ├── 265-waf-backend-b-instance-launched.png
│   ├── 266-waf-backend-b-ssm-online.png
│   ├── 267-waf-backend-a-apache-verification.png
│   ├── 268-waf-backend-b-apache-verification.png
│   ├── 269-waf-app-sg-final-outbound-rules.png
│   ├── 270-waf-private-route-table-after-nat-route-removal.png
│   ├── 271-waf-temporary-nat-gateway-deleted.png
│   ├── 272-waf-temporary-nat-elastic-ip-released.png
│   ├── 273-waf-alb-basic-network-configuration.png
│   ├── 274-waf-alb-security-group-selection.png
│   ├── 275-waf-target-group-basic-health-check-config.png
│   ├── 276-waf-target-group-registered-backends.png
│   ├── 277-waf-alb-http-listener-target-group.png
│   ├── 278-waf-alb-created.png
│   ├── 279-waf-alb-target-health.png
│   ├── 280-waf-alb-baseline-http-test.png
│   ├── 281-waf-protection-pack-alb-selection.png
│   ├── 282-waf-ip-set-created.png
│   ├── 283-waf-protection-pack-rule-review.png
│   ├── 284-waf-protection-pack-created.png
│   ├── 285-waf-ip-blocking-403-test.png
│   ├── 286-waf-ip-allow-after-count-mode.png
│   └── 287-waf-ip-block-rule-restored-to-block.png
│
└── README.md
```

---

## 🧪 Hands-On Labs

The project was built as a sequence of practical AWS networking labs.

### Lab 01 — VPC

Created a custom VPC and learned:

- CIDR blocks
- VPC configuration
- Availability Zones
- VPC Resource Map
- IPv4 addressing

Documentation:

[01 — VPC](docs/01-vpc.md)

### Lab 02 — Subnets

Created public and private subnets across Availability Zones.

Documentation:

[02 — Subnets](docs/02-subnets.md)

### Lab 03 — Internet Gateway

Created and attached an Internet Gateway to provide Internet connectivity for the public subnet.

Documentation:

[03 — Internet Gateway](docs/03-internet-gateway.md)

### Lab 04 — Route Tables

Configured public and private route tables and associated them with the appropriate subnets.

Documentation:

[04 — Route Tables](docs/04-route-tables.md)

### Lab 05 — NAT Gateway

Created a NAT Gateway and configured the private route table to provide outbound Internet connectivity.

Documentation:

[05 — NAT Gateway](docs/05-nat-gateway.md)

### Lab 06 — EC2 in VPC

Deployed public and private EC2 instances and tested private/public connectivity.

Documentation:

[06 — EC2 in VPC](docs/06-ec2-in-vpc.md)

### Lab 07 — EC2 User Data

Used EC2 User Data to automatically install and configure Apache.

Documentation:

[07 — EC2 User Data](docs/07-ec2-user-data.md)

### Lab 08 — Security Groups

Configured Security Groups and tested SSH and HTTP connectivity.

Documentation:

[08 — Security Groups](docs/08-security-groups.md)

### Lab 09 — Application Load Balancer

Created an internet-facing Application Load Balancer, Target Group, listener, and EC2 targets.

Documentation:

[09 — Application Load Balancer](docs/09-application-load-balancer.md)

### Lab 10 — VPC Peering

Connected VPCs across AWS Regions using VPC Peering and validated private IPv4 connectivity.

Documentation:

[10 — VPC Peering](docs/10-vpc-peering.md)

### Lab 11 — Transit Gateway

Connected multiple VPCs through a centralized Transit Gateway.

Documentation:

[11 — Transit Gateway](docs/11-transit-gateway.md)

### Lab 12 — Transit Gateway Cross-Region Peering

Connected regional Transit Gateways using Transit Gateway Peering and validated cross-region private connectivity.

Documentation:

[12 — Transit Gateway Cross-Region Peering](docs/12-transit-gateway-cross-region-peering.md)

### Lab 13 — VPC Endpoint

Implemented Gateway and Interface VPC Endpoints to provide private AWS service connectivity.

Documentation:

[13 — VPC Endpoint](docs/13-vpc-endpoint.md)

### Lab 14 — VPC Flow Logs

Implemented VPC Flow Logs with CloudWatch Logs and analyzed captured network traffic metadata.

Documentation:

[14 — VPC Flow Logs](docs/14-vpc-flow-logs.md)

### Lab 15 — Network Load Balancer

Created an internet-facing Network Load Balancer with a TCP port 80 listener and two healthy EC2 backend targets.

Documentation:

[15 — Network Load Balancer](docs/15-network-load-balancer.md)

### Lab 16 — Gateway Load Balancer

Built a two-VPC GWLB inspection architecture using PrivateLink, a GWLBe, GENEVE, and a Linux appliance running `gwlbtun`. Validated outbound and return HTTPS traffic and demonstrated temporary TCP/443 packet filtering with Linux `tc`.

Documentation:

[16 — Gateway Load Balancer](docs/16-gateway-load-balancer.md)

### Lab 17 — AWS WAF and Shield

Protected an internet-facing Multi-AZ Application Load Balancer with a Regional AWS WAF Protection Pack. Tested a custom IP-based rule in Block and Count modes, configured the AWS Managed Core Rule Set in Count mode, and verified access to two private Apache backends. Managed the private EC2 instances through SSM interface endpoints without inbound SSH or public IPv4 addresses.

Documentation:

[17 — AWS WAF and Shield](docs/17-aws-waf-and-shield.md)

---

## 🌐 Network Configuration

### Primary VPC

| Resource | Configuration |
|---|---|
| VPC | `31.0.0.0/16` |
| Region | `ap-south-1` |
| Availability Zones | `ap-south-1a`, `ap-south-1b` |
| Public Subnet | Public |
| Private Subnet | Private |
| Internet Gateway | Attached |
| NAT Gateway | Configured |
| Public Route Table | Internet Gateway route |
| Private Route Table | NAT Gateway route |

### VPC Peering Lab

| Resource | Region | CIDR |
|---|---|---|
| Mumbai VPC | `ap-south-1` | `31.0.0.0/16` |
| N. Virginia VPC | `us-east-1` | `41.0.0.0/16` |

### Transit Gateway Lab

| VPC | CIDR |
|---|---|
| AWS Course VPC | `31.0.0.0/16` |
| Demo Course VPC | `71.0.0.0/16` |
| Redshift VPC | `10.0.0.0/16` |

### Transit Gateway Cross-Region Lab

| Region | VPC CIDR |
|---|---|
| Mumbai — `ap-south-1` | `31.0.0.0/16` |
| N. Virginia — `us-east-1` | `41.0.0.0/16` |

### VPC Endpoint Lab

| Resource | Configuration |
|---|---|
| VPC | `31.0.0.0/16` |
| Public Subnet | Existing public subnet |
| Private Subnet | Existing private subnet |
| Public EC2 | `Public-S3-Endpoint-Test` |
| Private EC2 | `Private-S3-Endpoint-Test` |
| Gateway Endpoint | S3 |
| Interface Endpoint | SSM |
| Interface Endpoint | SSMMessages |
| Interface Endpoint | STS |
| IAM Role | `EC2-S3-VPC-Endpoint-Role` |

### VPC Flow Logs Lab

| Resource | Configuration |
|---|---|
| VPC | `12.0.0.0/16` |
| Public Subnet | `12.0.1.0/24` |
| Private Subnet | `12.0.2.0/24` |
| EC2 | Public subnet |
| ENI | `eni-<lab-specific-id>` |
| CloudWatch Log Group | `/vpc/flow-logs` |
| IAM Role | `VPCFlowLogs-CloudWatch-Role` |
| IAM Policy | `VPCFlowLogs-CloudWatch-Policy` |
| Flow Log | `VPCFlowLogs-to-CloudWatch` |
| Traffic Type | `All` |
| Aggregation | `1 minute` |
| Destination | CloudWatch Logs |

### Network Load Balancer Lab

| Resource | Configuration |
|---|---|
| VPC | `31.0.0.0/16` |
| Public Subnet | `31.0.1.0/24` |
| Availability Zone | `ap-south-1a` |
| EC2 Server 1 | `NLB-Server-1` |
| EC2 Server 2 | `NLB-Server-2` |
| Target Group | `NLB-Target-Group` |
| Target Protocol | `TCP :80` |
| Health Check | `HTTP /` |
| Network Load Balancer | `NLB-Lab` |
| Scheme | Internet-facing |
| Listener | `TCP :80` |

### Gateway Load Balancer Lab

| Resource | Configuration |
|---|---|
| Region | `ap-south-1` |
| Availability Zone | `ap-south-1a` |
| Application VPC | `application_vpc` — `10.10.0.0/16` |
| Application public subnet | `10.10.1.0/24` |
| Application private subnet | `10.10.2.0/24` |
| Application GWLBe subnet | `10.10.3.0/24` |
| Security VPC | `security_vpc` — `10.20.0.0/16` |
| Security public subnet | `10.20.1.0/24` |
| Security appliance subnet | `10.20.2.0/24` |
| Security GWLB subnet | `10.20.3.0/24` |
| Application EC2 | `app_ec2` — Ubuntu 24.04 LTS, `t3.micro`, private |
| Security appliance EC2 | `security_appliance_ec2` — Ubuntu 24.04 LTS, `t3.small`, private |
| GWLB | `security_gwlb` |
| Target group | `security_gwlb_target_group` — GENEVE UDP `6081` |
| Target health check | TCP `80` |
| Endpoint service | `security_endpoint_service` |
| Consumer endpoint | `app_gwlb_endpoint` |
| Tunnel handler | AWS `gwlbtun` v3.3 |
| Application NAT Gateway | `app_nat_gateway` |
| Security NAT Gateway | `security_nat_gateway` — appliance management/package egress |
| Application outbound route | `0.0.0.0/0 → app_gwlb_endpoint` in `app_private_rt` |
| Endpoint subnet egress route | `0.0.0.0/0 → app_nat_gateway` in `app_private_gwlbe_rt` |
| Return inspection route | `10.10.2.0/24 → app_gwlb_endpoint` in `app_public_rt` |
| Validation | GENEVE/GWI/GWO captures, HTTPS `HTTP/2 200`, return-path verification, temporary `tc` drop test |

### AWS WAF and Shield Lab

| Resource | Configuration |
|---|---|
| Region | `ap-south-1` (Mumbai) |
| VPC | `waf-lab-vpc` — `10.30.0.0/16` |
| Availability Zones | `ap-south-1a`, `ap-south-1b` |
| Public Subnets | `10.30.1.0/24`, `10.30.2.0/24` |
| Private Subnets | `10.30.11.0/24`, `10.30.12.0/24` |
| Internet Gateway | `waf-lab-igw` |
| Public Route Table | `waf-public-rt` — `0.0.0.0/0 → waf-lab-igw` |
| Final Private Route Table | `waf-private-rt` — `10.30.0.0/16 → local` only |
| Application Load Balancer | `waf-lab-alb` — internet-facing, IPv4, HTTP `:80`, public subnets A and B |
| Target Group | `waf-backend-tg` — instance targets, HTTP `:80`, health check `/`, success code `200` |
| Backend A | `waf-backend-a` — Ubuntu 24.04 LTS, `t3.micro`, Private Subnet A, Apache `:80` |
| Backend B | `waf-backend-b` — Ubuntu 24.04 LTS, `t3.micro`, Private Subnet B, Apache `:80` |
| Backend Public IPv4 | None on either backend |
| WAF Protection Pack | `waf-networking-lab-protection` — Regional, associated with `waf-lab-alb`, default action Allow |
| WAF IP Set | `waf-lab-ip-set` — Regional IPv4, one test client address in `/32` notation |
| Custom WAF Rule | `waf-lab-ip-block-rule` — final action Block |
| Managed Rule Group | `AWS-AWSManagedRulesCommonRuleSet` — individual rule actions overridden to Count |
| SSM Interface Endpoints | `waf-ssm-endpoint` and `waf-ssmmessages-endpoint` |
| SSM Endpoint Placement | Both endpoint services in both private subnets; four endpoint ENIs total |
| IAM Role | `waf-ec2-ssm-role` with `AmazonSSMManagedInstanceCore` |
| Security Groups | `waf-alb-sg`, `waf-app-sg`, `waf-ssm-endpoint-sg` |
| WAF Validation | Block → HTTP `403`; Count → backend access restored; final action restored to Block |
| AWS Shield | Shield Standard automatically available; Shield Advanced not subscribed to or separately configured |
| Temporary NAT | NAT Gateway and EIP used for Apache installation, then deleted/released |

---

## 🔐 Security Group Configuration

The project uses Security Groups as the instance-level network access control mechanism.

Typical rules used during the lab included:

### SSH

```text
Protocol : TCP
Port     : 22
Source   : 0.0.0.0/0
```

### HTTP

```text
Protocol : TCP
Port     : 80
Source   : 0.0.0.0/0
```

These settings were used for learning and testing.

For production environments, administrative access should generally be restricted to trusted source addresses or managed access mechanisms.

### AWS WAF Lab Security Groups

The WAF lab used a separate, more restrictive Security Group design:

| Security Group | Attached to | Inbound | Final outbound |
|---|---|---|---|
| `waf-alb-sg` | `waf-lab-alb` | TCP `80` from `0.0.0.0/0` | TCP `80` to `waf-app-sg` |
| `waf-app-sg` | Both private backend EC2 instances | TCP `80` from `waf-alb-sg` | TCP `443` to `waf-ssm-endpoint-sg` |
| `waf-ssm-endpoint-sg` | SSM interface endpoint ENIs | TCP `443` from `waf-app-sg` | Default outbound rule retained |

The backend Security Group has no inbound SSH rule or public inbound HTTP rule. Temporary Internet-bound TCP `80` and `443` egress rules were used only during Apache package installation and were removed afterward.

---

## 💻 EC2 User Data

EC2 User Data was used to automate Apache installation and configuration during instance launch.

Example:

```bash
#!/bin/bash

dnf update -y

dnf install -y httpd

systemctl enable httpd
systemctl start httpd

echo "Hello from Apache Server" > /var/www/html/index.html
```

The resulting web server was validated using:

```bash
curl http://<PUBLIC-IP>
```

---

## ⚖️ Application Load Balancer

The Application Load Balancer lab demonstrates:

```text
Internet
   |
   ↓
Application Load Balancer
   |
   ↓
Target Group
   |
   ├── EC2 Instance
   |
   └── EC2 Instance
```

The ALB was configured with:

- Internet-facing scheme
- HTTP listener
- Target Group
- EC2 target registration
- Health checks
- Security Group
- DNS name

The public EC2 instances were used as backend targets.

The private EC2 instance was registered in the Target Group, but it was unhealthy because the ALB did not have a working network path to the target under the routing and security configuration used in this lab.

The private subnet in this lab does not have a direct Internet Gateway route, and the configured networking does not provide a working path for the ALB health check to the private target.

Therefore, the ALB cannot successfully complete its HTTP health check against the private target in this architecture.

**Separate later lab:** Lab 17 builds a different, dedicated Multi-AZ ALB environment with two private EC2 targets. Both targets became Healthy, and the ALB was protected by an associated Regional AWS WAF Protection Pack. See [Lab 17 — AWS WAF and Shield](docs/17-aws-waf-and-shield.md) for that implementation. The two ALB exercises use separate lab configurations and should not be conflated.

---

## 🛡️ AWS WAF and Shield

Lab 17 demonstrates how AWS WAF protects an internet-facing Application Load Balancer while the application servers remain in private subnets.

### WAF association and rule configuration

The Regional Protection Pack (`waf-networking-lab-protection`) is associated with `waf-lab-alb`. AWS WAF evaluates requests through this association; it is not a separate network appliance or an additional VPC routing hop.

The lab configured:

- Regional IPv4 IP set — `waf-lab-ip-set`, containing the test client's public IPv4 address in `/32` format.
- Custom IP rule — `waf-lab-ip-block-rule`, with final action **Block**.
- AWS Managed Core Rule Set — `AWS-AWSManagedRulesCommonRuleSet`, with individual rule actions overridden to **Count**.
- Default WAF action — **Allow**.

The custom IP rule was validated by observing HTTP `403 Forbidden` in Block mode. Changing the same rule to Count allowed the backend response to return; the rule was then restored to Block. A CRS-specific matching request was not performed, so no CRS match is claimed as tested.

### Protected application architecture

The internet-facing ALB (`waf-lab-alb`) spans two public subnets in `ap-south-1a` and `ap-south-1b`. Its Target Group (`waf-backend-tg`) forwards HTTP port `80` traffic to two healthy Ubuntu 24.04 LTS EC2 instances in separate private subnets.

Both backends have no public IPv4 addresses and accept application HTTP only from the ALB Security Group. They are managed through Systems Manager Session Manager using the `ssm` and `ssmmessages` interface endpoints, with endpoint ENIs in both private subnets.

### AWS Shield scope

AWS Shield Standard is automatically available to AWS customers. Shield Advanced is a separate paid offering; it was not subscribed to or separately configured in this lab. The practical implementation and request-filtering tests were performed with AWS WAF.

Architecture: [AWS WAF and Shield Lab diagram](architecture/AWS-WAF-and-Shield-Architecture.png)

Full implementation: [17 — AWS WAF and Shield](docs/17-aws-waf-and-shield.md)

---

## 🔗 VPC Peering

The VPC Peering lab connected:

```text
Mumbai VPC
31.0.0.0/16
     |
     |
VPC Peering
     |
     |
Virginia VPC
41.0.0.0/16
```

The peering connection was configured using:

```text
Requester
    ↓
Peering Connection
    ↓
Accepter
```

Routes were added to both VPC route tables.

Connectivity was validated using private IPv4 addresses.

The lab demonstrated that VPC Peering is:

- One-to-one
- Non-transitive
- Route-table dependent
- Security Group dependent

---

## 🌐 Transit Gateway

The Transit Gateway lab used a centralized network architecture:

```text
                 Transit Gateway
                /       |       \
               /        |        \
              /         |         \
      AWS Course     Demo Course    Redshift
         VPC             VPC          VPC
      31.0.0.0/16     71.0.0.0/16   10.0.0.0/16
```

Each VPC was connected using a VPC attachment.

Connectivity depended on:

```text
VPC
 ↓
VPC Route Table
 ↓
Transit Gateway
 ↓
Transit Gateway Route Table
 ↓
VPC Attachment
 ↓
Destination VPC
```

The required remote VPC CIDR routes were configured in the VPC route tables.

The lab also included negative connectivity testing to understand the effect of missing routes.

---

## 🌍 Transit Gateway Cross-Region Peering

The cross-region Transit Gateway lab used:

```text
Mumbai
ap-south-1
31.0.0.0/16
      |
      |
Transit Gateway A
      |
      |
Transit Gateway Peering Attachment
      |
      |
Transit Gateway B
      |
      |
Virginia
us-east-1
41.0.0.0/16
```

The Mumbai Transit Gateway acted as the requester.

The N. Virginia Transit Gateway acted as the accepter.

The peering attachment was established successfully.

Private IPv4 communication was then tested between EC2 instances in the two regions.

The required VPC and Transit Gateway routes were configured to enable the traffic path.

---

## 🔌 VPC Endpoints

The VPC Endpoint lab demonstrates how AWS service connectivity can be provided without requiring general Internet access.

### S3 Gateway Endpoint

The S3 Gateway Endpoint was associated with both public and private route tables.

The private EC2 instance successfully ran:

```bash
aws s3 ls
```

This demonstrated private connectivity to S3.

### SSM Interface Endpoint

The SSM Interface Endpoint provided private connectivity to Systems Manager.

### SSMMessages Interface Endpoint

The SSMMessages Interface Endpoint provided the required private connectivity for Systems Manager Session Manager.

### STS Interface Endpoint

The STS Interface Endpoint provided a network path for:

```bash
aws sts get-caller-identity
```

The successful output showed that the EC2 instance was using the IAM role:

```text
EC2-S3-VPC-Endpoint-Role
```

Example observed output:

```text
sh-5.2$ aws sts get-caller-identity

{
    "UserId": "<AWS-USER-ID>:<INSTANCE-ID>",
    "Account": "<AWS-ACCOUNT-ID>",
    "Arn": "arn:aws:sts::<AWS-ACCOUNT-ID>:assumed-role/EC2-S3-VPC-Endpoint-Role/<SESSION-NAME>"
}
```

The IAM role used:

```text
EC2-S3-ListBuckets-Policy
AmazonSSMManagedInstanceCore
```

The private EC2 did not contain manually configured permanent AWS access keys.

### Negative Internet Test

The private EC2 was tested using:

```bash
curl -I --connect-timeout 5 --max-time 10 https://google.com
```

The request timed out.

This demonstrated that:

```text
S3 access
   ↓
VPC Endpoint
   ↓
Successful

General Internet
   ↓
No Internet route
   ↓
Blocked
```

The test confirmed that AWS service connectivity through VPC Endpoints can work independently from general Internet connectivity.

---

## 📊 VPC Flow Logs Validation

The VPC Flow Logs lab used:

```text
VPC
12.0.0.0/16
```

with:

```text
Public Subnet
12.0.1.0/24

Private Subnet
12.0.2.0/24
```

The public EC2 network interface was:

```text
eni-<lab-specific-id>
```

The CloudWatch Log Group was:

```text
/vpc/flow-logs
```

The IAM role was:

```text
VPCFlowLogs-CloudWatch-Role
```

The IAM policy was:

```text
VPCFlowLogs-CloudWatch-Policy
```

The VPC Flow Log was:

```text
VPCFlowLogs-to-CloudWatch
```

The Flow Log configuration used:

```text
Traffic Type : All
Aggregation  : 1 minute
Destination  : CloudWatch Logs
```

### IAM Policy

The custom IAM policy used by the Flow Logs role was:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "*"
    }
  ]
}
```

### Traffic Generation

Traffic was generated from the EC2 instance using:

```bash
ping -c 4 google.com
```

The resulting VPC Flow Log records were then inspected in CloudWatch Logs.

### Example Flow Log Record

The following record is a sanitized example based on the lab output. The ENI identifier is represented by a placeholder because ENI IDs are specific to each deployment:

```text
2 <AWS-ACCOUNT-ID> eni-<lab-specific-id> 192.0.2.1 12.0.1.18 45819 43073 6 1 52 1790621790 1790621816 REJECT OK
```

Important fields from the record included:

| Field | Observed Value |
|---|---|
| Version | `2` |
| Account ID | `<AWS-ACCOUNT-ID>` |
| ENI | `eni-<lab-specific-id>` |
| Source IP | `192.0.2.1` |
| Destination IP | `12.0.1.18` |
| Source Port | `45819` |
| Destination Port | `43073` |
| Protocol | `6` |
| Packets | `1` |
| Bytes | `52` |
| Action | `REJECT` |
| Log Status | `OK` |

Protocol `6` represents TCP.

The `REJECT` action demonstrates that Flow Logs can record traffic that was rejected somewhere along the network path.

The Flow Log record itself does not establish which specific network or security control caused the rejection. Additional investigation using route tables, Security Groups, Network ACLs, and other relevant configuration would be required to determine the exact cause.

### ENI Correlation

The actual ENI ID was correlated with the EC2 instance used during the lab. That identifier is environment-specific and is intentionally not included in this README. To perform the same correlation in your own account, use the ENI value in your Flow Log record and look it up under EC2 network interfaces.

This demonstrates an important troubleshooting technique:

```text
Flow Log Record
      ↓
ENI
      ↓
EC2 Network Interface
      ↓
Instance
      ↓
Network Configuration
```

---

## 📸 VPC Flow Logs Screenshots

The VPC Flow Logs implementation includes the following screenshots:

### IAM Policy

![VPC Flow Logs IAM Policy JSON](screenshots/190-vpc-flow-logs-iam-policy-json.png)

![VPC Flow Logs IAM Policy Created](screenshots/191-vpc-flow-logs-iam-policy-created.png)

### IAM Role

![VPC Flow Logs IAM Role Trust Policy](screenshots/192-vpc-flow-logs-iam-role-trust-policy.png)

![VPC Flow Logs IAM Role Created](screenshots/193-vpc-flow-logs-iam-role-created.png)

![VPC Flow Logs IAM Role Permissions](screenshots/194-vpc-flow-logs-iam-role-permissions.png)

### CloudWatch Log Group

![VPC Flow Logs CloudWatch Log Group Configuration](screenshots/195-vpc-flow-logs-cloudwatch-log-group-configuration.png)

![VPC Flow Logs CloudWatch Log Group Created](screenshots/196-vpc-flow-logs-cloudwatch-log-group-created.png)

### Flow Log Configuration

![VPC Flow Logs Configuration](screenshots/197-vpc-flow-logs-configuration.png)

![VPC Flow Log Created](screenshots/198-vpc-flow-log-created.png)

### EC2 and ENI

![VPC Flow Logs EC2 Configuration](screenshots/199-vpc-flow-logs-ec2-configuration.png)

![VPC Flow Logs EC2 Running](screenshots/200-vpc-flow-logs-ec2-running.png)

![VPC Flow Logs EC2 ENI](screenshots/201-vpc-flow-logs-ec2-eni.png)

### Traffic Generation

![VPC Flow Logs Traffic Generation](screenshots/202-vpc-flow-logs-traffic-generation.png)

### CloudWatch Logs

![VPC Flow Logs Log Stream](screenshots/203-vpc-flow-logs-log-stream.png)

![VPC Flow Logs Records](screenshots/204-vpc-flow-logs-records.png)

---

## 📊 Network Load Balancer Validation

The Network Load Balancer lab included the following validation screenshots.

### VPC and Backend Server 1

![NLB VPC](screenshots/205-nlb-vpc.png)

![NLB Server 1 Configuration](screenshots/206-nlb-server-1-configuration.png)

![NLB Server 1 User Data](screenshots/207-nlb-server-1-user-data.png)

![NLB Server 1 Running](screenshots/208-nlb-server-1-running.png)

![NLB Server 1 Apache Test](screenshots/209-nlb-server-1-apache-test.png)

### Backend Server 2

![NLB Server 2 Configuration](screenshots/210-nlb-server-2-configuration.png)

![NLB Server 2 User Data](screenshots/211-nlb-server-2-user-data.png)

![NLB Server 2 Running](screenshots/212-nlb-server-2-running.png)

![NLB Server 2 Apache Test](screenshots/213-nlb-server-2-apache-test.png)

### Target Group

![NLB Target Group Configuration](screenshots/214-nlb-target-group-configuration.png)

![NLB Target Group Targets](screenshots/215-nlb-target-group-targets.png)

![NLB Target Group Created](screenshots/216-nlb-target-group-created.png)

### NLB and Target Health

![NLB Targets Healthy](screenshots/217-nlb-targets-healthy.png)

![NLB Network Mapping](screenshots/218-nlb-network-mapping.png)

![NLB Listener and Routing](screenshots/219-nlb-listener-and-routing.png)

![NLB Provisioning](screenshots/220-nlb-provisioning.png)

![NLB Active](screenshots/221-nlb-active.png)

![NLB First Request](screenshots/222-nlb-first-request.png)

### NLB Backend Validation

![NLB Second Backend Response](screenshots/223-nlb-second-backend-response.png)

---

## 📖 Detailed Implementation

The complete hands-on implementation is divided into 17 documentation sections.

### 1. VPC

[Read the VPC implementation →](docs/01-vpc.md)

### 2. Subnets

[Read the Subnets implementation →](docs/02-subnets.md)

### 3. Internet Gateway

[Read the Internet Gateway implementation →](docs/03-internet-gateway.md)

### 4. Route Tables

[Read the Route Tables implementation →](docs/04-route-tables.md)

### 5. NAT Gateway

[Read the NAT Gateway implementation →](docs/05-nat-gateway.md)

### 6. EC2 in VPC

[Read the EC2 implementation →](docs/06-ec2-in-vpc.md)

### 7. EC2 User Data

[Read the EC2 User Data implementation →](docs/07-ec2-user-data.md)

### 8. Security Groups

[Read the Security Groups implementation →](docs/08-security-groups.md)

### 9. Application Load Balancer

[Read the Application Load Balancer implementation →](docs/09-application-load-balancer.md)

### 10. VPC Peering

[Read the VPC Peering implementation →](docs/10-vpc-peering.md)

### 11. Transit Gateway

[Read the Transit Gateway implementation →](docs/11-transit-gateway.md)

### 12. Transit Gateway Cross-Region Peering

[Read the Transit Gateway Cross-Region Peering implementation →](docs/12-transit-gateway-cross-region-peering.md)

### 13. VPC Endpoint

[Read the VPC Endpoint implementation →](docs/13-vpc-endpoint.md)

### 14. VPC Flow Logs

[Read the VPC Flow Logs implementation →](docs/14-vpc-flow-logs.md)

### 15. Network Load Balancer

[Read the Network Load Balancer implementation →](docs/15-network-load-balancer.md)

### 16. Gateway Load Balancer

[Read the Gateway Load Balancer implementation →](docs/16-gateway-load-balancer.md)

### 17. AWS WAF and Shield

[Read the AWS WAF and Shield implementation →](docs/17-aws-waf-and-shield.md)

---

## 🧪 Practical Validation

The project focuses heavily on validating network behavior instead of only creating AWS resources.

Examples of validation performed include:

### Public EC2 Internet Connectivity

```bash
ping google.com
```

### Private EC2 Connectivity

Private IPv4 addresses were used to test communication between EC2 instances.

### HTTP Validation

```bash
curl http://<PUBLIC-IP>
```

### SSH Validation

```bash
ssh <user>@<public-ip>
```

### S3 VPC Endpoint Validation

```bash
aws s3 ls
```

### STS VPC Endpoint Validation

```bash
aws sts get-caller-identity
```

### IAM Role Credential Validation

```bash
aws configure list
```

The credential source showed that the EC2 instance was using IAM role credentials.

### General Internet Negative Test

```bash
curl -I --connect-timeout 5 --max-time 10 https://google.com
```

The private EC2 request timed out while S3 access through the VPC Endpoint succeeded.

### VPC Flow Logs Validation

```bash
ping -c 4 google.com
```

The resulting traffic metadata was observed in CloudWatch Logs.

### Network Load Balancer Validation

The NLB lab was validated by:

- Verifying both EC2 backend servers directly
- Registering both EC2 instances in the NLB target group
- Confirming both targets became `Healthy`
- Verifying the NLB listener on TCP port `80`
- Accessing the NLB DNS endpoint
- Confirming backend responses through the NLB

### AWS WAF and Shield Validation

The WAF lab was validated by:

- Confirming both private EC2 instances were Online in Systems Manager.
- Verifying Apache was active on both backend instances.
- Confirming both Target Group targets were Healthy.
- Accessing both backend responses through the same ALB DNS endpoint.
- Confirming the custom IP rule returned HTTP `403 Forbidden` in Block mode.
- Changing the custom IP rule to Count and confirming that a backend page returned.
- Restoring the custom IP rule to Block.
- Confirming the temporary NAT Gateway was deleted and its Elastic IP released.

The AWS Managed Core Rule Set was configured with individual rule actions overridden to Count, but no dedicated CRS matching request was performed.

### Gateway Load Balancer Validation

The GWLB lab was validated by:

- Confirming both VPCs, six subnets, route tables, and NAT Gateways were available
- Confirming both private EC2 instances were managed through Systems Manager
- Verifying `gwlbtun` v3.3 was running on the security appliance
- Confirming the GWLB target was `Healthy` and the listener was active
- Confirming the endpoint service was available and the consumer GWLBe connection was accepted
- Capturing outer GENEVE packets on `ens5` with `tcpdump`
- Capturing decapsulated traffic on GWI and pass-through traffic on GWO
- Confirming application HTTPS returned `HTTP/2 200`
- Verifying return packets traversed both GWI and GWO
- Adding a temporary `tc` flower rule to drop TCP/443 traffic from `10.10.2.248`
- Confirming the drop counter increased and HTTPS timed out while the rule was installed
- Removing the temporary rule and confirming HTTPS connectivity returned

---

## 🔍 Important Practical Lessons

### 1. A public subnet is defined by routing

A subnet is not public simply because it is named `public`.

A subnet is effectively public when its route table provides a path such as:

```text
0.0.0.0/0
      ↓
Internet Gateway
```

### 2. A private subnet can still access the Internet

A private subnet can have outbound Internet connectivity through:

```text
Private EC2
    ↓
Private Route Table
    ↓
NAT Gateway
    ↓
Internet Gateway
    ↓
Internet
```

The private EC2 does not need a public IPv4 address.

### 3. Route tables and Security Groups perform different jobs

Route tables determine where traffic is sent.

Security Groups determine whether traffic is allowed at the resource level.

Both need to be considered when troubleshooting connectivity.

### 4. VPC Peering is not transitive

If:

```text
VPC A ↔ VPC B
```

and:

```text
VPC B ↔ VPC C
```

this does not automatically mean:

```text
VPC A ↔ VPC C
```

### 5. Transit Gateway provides centralized connectivity

Transit Gateway provides a centralized architecture:

```text
VPC A
   \
VPC B → Transit Gateway
   /
VPC C
```

But route configuration is still required.

### 6. Cross-region Transit Gateway Peering requires routing

Creating the Transit Gateway Peering Attachment alone does not provide complete end-to-end connectivity.

The traffic path depends on:

```text
VPC Route
     ↓
Transit Gateway
     ↓
Peering Attachment
     ↓
Remote Transit Gateway
     ↓
Remote VPC Route
     ↓
Destination
```

### 7. VPC Endpoints can provide private AWS service access

The private EC2 was able to access S3 without general Internet connectivity because the S3 Gateway Endpoint provided the required service path.

### 8. IAM permissions and network connectivity are separate

An IAM role can provide permission to call an AWS service, but the instance still needs an appropriate network path to that service.

This distinction became especially clear during the STS test.

### 9. VPC Flow Logs provide visibility, not packet contents

VPC Flow Logs record metadata about network traffic.

They can help identify:

- Source IP
- Destination IP
- Source port
- Destination port
- Protocol
- Packet count
- Byte count
- Accept/reject action
- ENI

They do not provide the full contents of network packets.

### 10. ENI correlation is useful during troubleshooting

Flow Log records can be correlated with an Elastic Network Interface.

This allows a network engineer to move from:

```text
Flow Log
   ↓
ENI
   ↓
EC2
   ↓
Route / Security Configuration
```

during troubleshooting.

### 11. AWS WAF and an ALB perform different jobs

The ALB provides the application entry point and forwards allowed requests to healthy targets. AWS WAF evaluates web requests through its association with the ALB. WAF is not a separately deployed network appliance or a route-table hop.

### 12. Count and Block are different WAF actions

Block terminates a matching request; Count records the match without blocking it by that rule. The lab demonstrated this difference by observing HTTP `403` in Block mode and a backend response in Count mode.

### 13. Private backends do not need public IP addresses

The WAF lab placed both Apache backends in private subnets and allowed application HTTP only from the ALB Security Group. Session Manager access was provided through private SSM interface endpoints rather than inbound SSH.

### 14. Temporary provisioning access should be removed

The WAF lab used a NAT Gateway and temporary Internet-bound egress rules only to install Apache. Those resources and rules were removed after installation, leaving the private route table with the VPC local route only.

### 15. AWS WAF and AWS Shield are complementary, not interchangeable

AWS WAF evaluates configured web request rules. Shield Standard provides baseline DDoS protection and is automatically available; Shield Advanced is a separate paid offering and was not configured in this lab.

---

## 🧠 Key Concepts Learned

Through this project, I gained hands-on experience with:

- Amazon VPC architecture
- IPv4 CIDR addressing
- Public and private subnet design
- Availability Zones
- Internet Gateways
- AWS route tables
- Local VPC routing
- Default routes (`0.0.0.0/0`)
- Longest prefix matching
- Subnet-to-route-table associations
- Public vs. private subnet routing
- NAT Gateway configuration
- Private subnet outbound Internet connectivity
- Public and private EC2 deployment
- Public vs. private IPv4 addressing
- SSH connectivity
- Accessing private resources through a public instance
- Testing network connectivity
- AWS VPC Resource Map
- AWS Security Groups
- Security Group inbound rules
- Security Group outbound rules
- Stateful Security Groups
- HTTP access on TCP port `80`
- SSH access on TCP port `22`
- Security Groups vs. route tables
- EC2 User Data and instance bootstrapping
- Automated Apache installation
- Automated server initialization using Bash
- HTTP service validation using `curl`
- Application Load Balancers
- Target Groups
- EC2 target registration
- ALB listeners
- ALB security groups
- Target health checks
- Healthy and unhealthy targets
- Internet-facing load balancers
- Load balancing across multiple EC2 instances
- ALB DNS names
- Backend response validation
- AWS WAF Protection Packs (web ACLs)
- Regional WAF scope and ALB association
- WAF IP sets and IPv4 `/32` matching
- Custom WAF rules and rule priorities
- WAF Block and Count actions
- HTTP `403 Forbidden` request blocking
- AWS Managed Core Rule Set
- AWS WAF vs. AWS Shield
- Shield Standard vs. Shield Advanced
- Network Load Balancers
- Layer 4 load balancing
- TCP listeners
- NLB target groups
- NLB target health checks
- Internet-facing NLBs
- NLB DNS names
- Backend response validation through NLB
- VPC Peering
- Cross-region VPC connectivity
- VPC Peering requester and accepter concepts
- VPC Peering connection states
- Cross-region private IPv4 communication
- Route-table configuration for VPC Peering
- Bidirectional VPC Peering connectivity
- VPC Peering limitations
- Non-transitive VPC routing
- AWS Transit Gateway
- Transit Gateway VPC attachments
- Centralized connectivity between multiple VPCs
- Transit Gateway route-table configuration
- Private IPv4 communication through Transit Gateway
- Transit Gateway connectivity validation
- Negative connectivity testing
- Transit Gateway routing dependencies
- Transit Gateway Peering
- Cross-region Transit Gateway connectivity
- Transit Gateway requester and accepter concepts
- Transit Gateway Peering connection states
- Cross-region Transit Gateway route configuration
- Bidirectional private connectivity through Transit Gateway Peering
- VPC Peering vs. Transit Gateway architecture
- VPC Endpoints
- Gateway VPC Endpoints
- Interface VPC Endpoints
- S3 Gateway Endpoint
- S3 private connectivity from a private EC2
- Route-table integration with Gateway Endpoints
- Systems Manager Session Manager
- SSM and SSMMessages Interface Endpoints
- STS Interface Endpoint
- EC2 IAM Roles
- Temporary IAM credentials
- IAM permissions vs. network connectivity
- VPC Endpoint security groups
- Private AWS service access without general Internet connectivity
- Negative testing for private service connectivity
- VPC Flow Logs
- VPC Flow Logs record fields
- Elastic Network Interface correlation
- CloudWatch Logs integration
- Flow Log `ACCEPT` and `REJECT` actions
- Network traffic visibility and troubleshooting

One of the key concepts demonstrated by this project is that simply naming a subnet **public** or **private** does not determine its networking behavior.

Routing and resource configuration determine how resources communicate.

Security Groups provide an additional traffic-control layer at the resource level.

In this architecture:

```text
Public Subnet
0.0.0.0/0 → Internet Gateway
      ↓
Security Group
      ↓
TCP 80 → Apache
```

while:

```text
Private Subnet
0.0.0.0/0 → NAT Gateway
```

The private EC2 instance can therefore initiate outbound Internet connections without having a public IPv4 address or a direct Internet Gateway route.

EC2 User Data demonstrates how instance initialization tasks can be automated during launch instead of being performed manually after connecting to the server.

The Application Load Balancer demonstrates how a single internet-facing endpoint can distribute HTTP requests across multiple healthy backend EC2 instances.

VPC Peering demonstrates how two VPCs in different AWS Regions can communicate privately when the peering connection is active and the appropriate routes are configured on both sides.

Transit Gateway extends this concept by providing a centralized connectivity hub through which multiple VPCs can communicate using dedicated VPC attachments and appropriate route-table entries.

The Transit Gateway lab also demonstrates that creating attachments alone does not automatically establish end-to-end connectivity. The required remote VPC CIDR routes must be present in the VPC route tables.

Transit Gateway Cross-Region Peering extends this architecture by connecting two regional Transit Gateways through a Transit Gateway Peering Attachment.

The cross-region lab demonstrates that private communication between VPCs in different AWS Regions requires:

```text
VPC Attachment
       +
Transit Gateway Peering
       +
Remote VPC Routes
       +
Security Group Rules
       =
Private Cross-Region Connectivity
```

The final validation confirmed bidirectional private IPv4 connectivity between the Mumbai and Virginia EC2 instances.

VPC Flow Logs added a visibility layer to the project by capturing traffic metadata from the EC2 network interface and delivering the records to CloudWatch Logs. This demonstrated how Flow Logs can be used alongside route tables, Security Groups, and other networking controls during troubleshooting.

---

## 🧹 Resource Cleanup

AWS resources created for hands-on practice should be removed after completing the lab when they are no longer required.

Resources created throughout this project include:

- Custom VPCs
- Public subnets
- Private subnets
- Internet Gateways
- Public route tables
- Private route tables
- NAT Gateway
- NAT Gateway public IP / Elastic IP resources where applicable
- Public EC2 instances
- Private EC2 instance
- Security Groups
- Target Group
- Application Load Balancer
- AWS WAF Protection Pack (web ACL)
- AWS WAF IP set
- Network Load Balancer
- NLB Target Group
- NLB backend EC2 instances
- VPC Peering connection
- Additional VPC and networking resources used in the N. Virginia VPC Peering lab
- EC2 instances used for cross-region VPC connectivity testing
- Transit Gateway
- Transit Gateway VPC attachments
- Additional VPCs used for Transit Gateway testing
- EC2 instances used for Transit Gateway connectivity testing
- Regional Transit Gateways used for cross-region Transit Gateway Peering
- Transit Gateway Peering Attachment
- VPC attachments used for cross-region Transit Gateway connectivity
- EC2 instances used for cross-region Transit Gateway connectivity testing
- S3 Gateway VPC Endpoint
- SSM Interface VPC Endpoint
- SSMMessages Interface VPC Endpoint
- STS Interface VPC Endpoint
- VPC Endpoint security group
- IAM role and policy created for the VPC Endpoint lab
- VPC Flow Log
- CloudWatch Log Group used for VPC Flow Logs
- IAM role and policy created for the VPC Flow Logs lab
- Application and security VPCs created for the GWLB lab
- Six GWLB lab subnets and custom route tables
- Two GWLB lab NAT Gateways and Elastic IPs
- GWLB and its target group
- GWLB endpoint service and consumer GWLBe
- Four SSM interface endpoints created for the GWLB lab
- Application and security appliance EC2 instances
- IAM roles and security groups created for the GWLB lab
- Dedicated WAF lab VPC and its public and private subnets
- WAF lab Internet Gateway and public/private route tables
- WAF-protected Application Load Balancer and Target Group
- Two private WAF backend EC2 instances
- SSM and SSMMessages interface endpoints and their endpoint ENIs
- IAM instance role and instance profile used by the WAF backend instances
- WAF lab Security Groups for the ALB, backend instances, and SSM endpoints

NAT Gateway, public IPv4 resources, EC2 instances, Transit Gateway resources, GWLB, GWLBe, interface endpoints, and other running AWS resources can incur charges, so temporary lab resources should not be left running unnecessarily.

---

## ⚠️ Note

This project is intended for educational and hands-on AWS networking practice.

The architecture focuses on understanding AWS VPC networking concepts and is **not intended to represent a complete production environment**.

The VPC CIDR `31.0.0.0/16` follows the addressing used during the training lab. For real-world private VPC designs, RFC 1918 private address ranges such as `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16` would normally be used.

The Security Group configuration used in this lab allows SSH and HTTP from `0.0.0.0/0` for learning and testing purposes. Restricting administrative access to trusted source addresses or using managed access mechanisms is preferable in production environments.

The Application Load Balancer and Target Group configuration in this project is intended for learning and demonstration purposes.

The Network Load Balancer configuration is also intended for learning and demonstration purposes. The lab uses an Internet-facing NLB with a TCP port 80 listener and two EC2 targets running Apache.

The VPC Peering configuration is also intended for learning and demonstration purposes. VPC Peering is a one-to-one connection and does not provide transitive routing between multiple VPCs.

The Transit Gateway configuration is also intended for learning and demonstration purposes. Transit Gateway provides centralized connectivity between multiple attached VPCs, but the appropriate route-table configuration is still required for traffic to reach the intended destination.

The Transit Gateway Cross-Region Peering configuration is also intended for learning and demonstration purposes. Cross-region connectivity requires Transit Gateway Peering, appropriate VPC attachments, remote VPC routes, and compatible security rules.

The VPC Endpoint configuration is also intended for learning and demonstration purposes. The lab uses an S3 Gateway Endpoint and Interface Endpoints for SSM, SSMMessages, and STS to demonstrate private AWS service connectivity from a private EC2 instance.

The VPC Flow Logs configuration is also intended for learning and demonstration purposes. The lab sends VPC Flow Log records to CloudWatch Logs using an IAM role and policy configured for the Flow Logs service.

The Gateway Load Balancer configuration is also a learning lab. It uses two dedicated VPCs in one Availability Zone, one Linux appliance, a GWLBe, and a PrivateLink endpoint service. The appliance's `gwlbtun` and `tc` rules demonstrate GENEVE decapsulation, packet pass-through, and a temporary packet-drop policy; this should not be treated as a production firewall or a highly available multi-AZ design.

The AWS WAF and Shield lab is also an educational implementation. It uses an HTTP-only internet-facing ALB protected by a Regional WAF Protection Pack, two private EC2 backends, and private SSM interface endpoints. HTTPS/TLS, ACM certificates, custom DNS, and full WAF logging were outside the lab scope. The Core Rule Set was configured with individual rule actions overridden to Count, but no dedicated CRS matching request was performed. AWS Shield Advanced was not subscribed to or separately configured; the lab's practical request-filtering tests used AWS WAF.

The private EC2 in the VPC Endpoint lab was intentionally configured without a NAT Gateway route. S3 access succeeded through the S3 Gateway Endpoint, while the general Internet connectivity test timed out.

The EC2 instances used IAM Roles instead of manually configured permanent AWS access keys. The STS Interface Endpoint was added after observing that the private EC2 did not have a network path to STS during the identity test.

The project will continue to evolve as additional AWS networking concepts are implemented.