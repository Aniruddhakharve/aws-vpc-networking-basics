# 🛡️ AWS Gateway Load Balancer (GWLB)

## 📌 Overview

A **Gateway Load Balancer (GWLB)** is an AWS load balancer designed to send network traffic through virtual security appliances such as firewalls, IDS/IPS and packet-inspection systems. It uses **GENEVE over UDP 6081** to deliver traffic to registered appliances.

In this lab, we built two separate VPCs:

- `application_vpc` — contains a private application EC2 instance.
- `security_vpc` — contains the Gateway Load Balancer and a private Linux appliance running the AWS `gwlbtun` tunnel handler.

The application VPC connects to the GWLB service through a **Gateway Load Balancer Endpoint (GWLBe)** and AWS PrivateLink. Both outbound application traffic and its return traffic are sent through the inspection appliance before the connection completes. The overview below shows the outbound direction; Section 4 contains the full architecture image and the separate return-flow explanation.

### Lab flow

```text
Private app_ec2
      |
      v
Application GWLBe
      |
      v
AWS PrivateLink
      |
      v
Security GWLB
      |
      | GENEVE / UDP 6081
      v
Linux security appliance
      |
      v
GWI -> tc -> GWO
      |
      v
Security GWLB -> GWLBe
      |
      v
Application NAT Gateway -> Internet
```

---

## Table of Contents

- [1. What is a Gateway Load Balancer?](#1-what-is-a-gateway-load-balancer)
- [2. Why Do We Need GWLB?](#2-why-do-we-need-gwlb)
- [3. Important Concepts Used in This Lab](#3-important-concepts-used-in-this-lab)
- [4. Lab Architecture and Packet Flow](#4-lab-architecture-and-packet-flow)
  - [4.1 Main AWS Architecture](#41-main-aws-architecture)
  - [4.2 Outbound and Return Packet Flow Diagram](#42-outbound-and-return-packet-flow-diagram)
  - [4.3 Outbound Packet Flow](#43-outbound-packet-flow--application-to-internet)
  - [4.4 Return Packet Flow](#44-return-packet-flow--internet-to-application)
  - [4.5 Combined Flow](#45-combined-flow--complete-lab-at-a-glance)
- [5. Lab Environment](#5-lab-environment)
- [6. Hands-On Implementation](#6-hands-on-implementation)
- [7. Validate the Complete Traffic Path](#7-validate-the-complete-traffic-path)
- [8. Demonstrate Packet Filtering with Linux tc](#8-demonstrate-packet-filtering-with-linux-tc)
- [9. Troubleshooting](#9-troubleshooting)
- [10. Cleanup](#10-cleanup)
- [11. Screenshot Evidence](#11-screenshot-evidence--complete-lab)
- [12. Interview Questions](#12-interview-questions)
- [13. How to Explain This Lab in an Interview](#13-how-to-explain-this-lab-in-an-interview)
- [14. Final Lab Result](#14-final-lab-result)

---

## 1. 🎯 What is a Gateway Load Balancer?

A **Gateway Load Balancer (GWLB)** is used when network traffic must pass through security or inspection appliances before reaching its destination.

Examples of appliances include:

- Firewalls
- Intrusion Detection Systems (IDS)
- Intrusion Prevention Systems (IPS)
- Deep packet inspection appliances

GWLB distributes traffic across healthy appliance targets and uses GENEVE encapsulation to carry the original packets to them.

## 2. 🤔 Why Do We Need GWLB?

Suppose a private application instance needs internet access, but the organization requires its traffic to be inspected by a firewall first.

Without an inspection layer:

```text
Application EC2 -> NAT Gateway -> Internet
```

With GWLB:

```text
Application EC2 -> GWLB -> Security Appliance -> NAT Gateway -> Internet
```

GWLB provides a managed way to insert virtual appliances into the traffic path without placing the appliance directly inside the application subnet.

## 3. 🧠 Important Concepts Used in This Lab

| Component | What it does | Why we used it |
|---|---|---|
| **GWLB** | Distributes traffic to virtual appliances | Sends application packets to our Linux inspection appliance |
| **GWLBe** | Consumer-side endpoint for a GWLB service | Gives the application route table a target for inspected traffic |
| **PrivateLink Endpoint Service** | Exposes a provider service privately to consumers | Connects the application VPC to the security VPC without VPC Peering |
| **GENEVE** | Encapsulates the original packet inside an outer packet | Carries packets between GWLB and the appliance using UDP 6081 |
| **`gwlbtun`** | AWS sample GENEVE tunnel handler | Decapsulates packets and creates GWI/GWO tunnel interfaces |
| **GWI / GWO** | Incoming / outgoing tunnel interfaces | Provides the packet-processing path through the appliance |
| **Linux `tc`** | Traffic Control utility | Redirects packets from GWI to GWO and demonstrates packet filtering |
| **NAT Gateway** | Allows private IPv4 workloads to initiate internet connections | Provides internet egress after application traffic is inspected |
| **Internet Gateway** | Connects a VPC to the internet | Provides the internet path for the public NAT subnet |
| **Interface VPC Endpoint** | Private connection to supported AWS services | Allows Session Manager management of private EC2 instances |
| **SSM Session Manager** | Browser/CLI-based instance management | Lets us manage both EC2 instances without public IPs or inbound SSH |

### GWLBe vs PrivateLink

The GWLBe is the endpoint created in the consumer VPC. The endpoint service is published by the provider VPC. AWS PrivateLink provides the private service connection between them.

### NAT Gateway — why do we need it?

A NAT Gateway allows instances in a private subnet to initiate connections to the internet without assigning them public IP addresses. It translates the private source address for outbound connections and reverses that translation for responses.

We created **two NAT Gateways for separate purposes**:

- `app_nat_gateway` — application internet egress, after GWLB inspection.
- `security_nat_gateway` — package downloads and management egress for the private security appliance.

### VPC Interface Endpoints — why do we need them?

The EC2 instances have no public IP addresses. We therefore created private interface endpoints for Systems Manager so that Session Manager can communicate with the instances without requiring an inbound SSH rule or a bastion host.

For each VPC we created:

- `com.amazonaws.ap-south-1.ssm`
- `com.amazonaws.ap-south-1.ssmmessages`

---

## 4. 🏗️ Lab Architecture and Packet Flow

### 4.1 Main AWS Architecture

The architecture diagram shows the actual resource placement used in this lab: the application VPC (consumer), the security VPC (provider), their subnets, route tables, NAT Gateways, GWLB endpoint service, and the private security appliance.

![AWS VPC Gateway Load Balancer Architecture](../architecture/AWS-VPC-Gateway-Load-Balancer-Architecture.png)

**Image:** `architecture/AWS-VPC-Gateway-Load-Balancer-Architecture.png`

### 4.2 Outbound and Return Packet Flow Diagram

Use this companion diagram when tracing a single HTTPS connection. Blue represents the outbound request from the application EC2 to the Internet; orange represents the response returning to the application EC2. The numbered arrows provide a quick sequence; the explanations below expand the route-table and appliance-processing stages.

![GWLB outbound and return packet flow](../architecture/AWS-GWLB-Outbound-and-Return-Packet-Flow.png)

**Image:** `architecture/AWS-GWLB-Outbound-and-Return-Packet-Flow.png`

### 4.3 Outbound Packet Flow — Application to Internet

The application starts an HTTPS connection. The packet is inspected by the security appliance before it reaches the application NAT Gateway.

1. `app_ec2` sends an HTTPS request.
2. `app_private_rt` sends the Internet-bound packet to `app_gwlb_endpoint`.
3. The GWLBe connects through AWS PrivateLink to `security_endpoint_service` in the provider VPC.
4. `security_gwlb` selects the registered appliance target and sends the packet using GENEVE over UDP `6081`.
5. `security_appliance_ec2` receives the outer GENEVE packet on `ens5`. `gwlbtun` decapsulates the original packet onto the `gwi-*` interface.
6. The pass-through `tc` ingress rule sends the packet from GWI to the matching `gwo-*` interface. `gwlbtun` returns the processed flow through GWLB.
7. GWLB sends the inspected flow back through PrivateLink and the GWLBe.
8. The GWLBe subnet uses `app_private_gwlbe_rt`, whose default route points to `app_nat_gateway`.
9. The NAT Gateway translates the source address. `app_public_rt` sends the packet through `app_igw` to the Internet.

### 4.4 Return Packet Flow — Internet to Application

The NAT Gateway reverses its translation for the response. The more-specific route in `app_public_rt` sends the response to the GWLBe for inspection before it reaches the application instance.

1. The Internet response arrives through `app_igw` and reaches `app_nat_gateway`.
2. `app_nat_gateway` reverses the source NAT translation. The destination is now the private application address.
3. `app_public_rt` matches the more-specific route `10.10.2.0/24 → app_gwlb_endpoint` and sends the response to the GWLBe.
4. The GWLBe and PrivateLink carry the flow to `security_gwlb`.
5. GWLB sends the response to the appliance using GENEVE over UDP `6081`.
6. `gwlbtun` decapsulates the packet onto GWI; the `tc` pass-through rule sends it to GWO. The handler returns it to GWLB.
7. GWLB and PrivateLink return the inspected response to `app_gwlb_endpoint`.
8. `app_private_gwlbe_rt` uses the local VPC route to deliver the response to `app_ec2`.

### 4.5 Combined Flow — Complete Lab at a Glance

**Outbound request**

```text
app_ec2
  -> app_private_rt
  -> app_gwlb_endpoint (GWLBe)
  -> AWS PrivateLink / security_endpoint_service
  -> security_gwlb
  -> GENEVE over UDP 6081
  -> security_appliance_ec2 (ens5)
  -> gwlbtun decapsulation
  -> GWI -> tc pass-through -> GWO
  -> gwlbtun / security_gwlb
  -> PrivateLink / app_gwlb_endpoint
  -> app_private_gwlbe_rt
  -> app_nat_gateway
  -> app_public_rt -> app_igw
  -> Internet
```

**Return response**

```text
Internet
  -> app_igw
  -> app_nat_gateway (reverse NAT)
  -> app_public_rt (10.10.2.0/24 -> app_gwlb_endpoint)
  -> app_gwlb_endpoint (GWLBe)
  -> AWS PrivateLink / security_endpoint_service
  -> security_gwlb
  -> GENEVE over UDP 6081
  -> security_appliance_ec2 (ens5)
  -> gwlbtun decapsulation
  -> GWI -> tc pass-through -> GWO
  -> gwlbtun / security_gwlb
  -> PrivateLink / app_gwlb_endpoint
  -> app_private_gwlbe_rt (local route)
  -> app_ec2
```

**Important:** Both directions of the connection traverse the GWLB inspection path. The return route in `app_public_rt` is essential; without it, response traffic could bypass the inspection endpoint.

---

## 5. 🧪 Lab Environment

### AWS Region

```text
Region: ap-south-1 (Mumbai)
Availability Zone: ap-south-1a
IP version: IPv4
```

### Application VPC

| Resource | Name | CIDR / Configuration |
|---|---|---|
| VPC | `application_vpc` | `10.10.0.0/16` |
| Public subnet | `app_public_subnet` | `10.10.1.0/24` |
| Private subnet | `app_private_subnet` | `10.10.2.0/24` |
| GWLBe subnet | `app_private_gwlbe_subnet` | `10.10.3.0/24` |
| Internet Gateway | `app_igw` | Attached to application VPC |
| NAT Gateway | `app_nat_gateway` | In application public subnet |
| Application EC2 | `app_ec2` | Ubuntu Server 24.04 LTS, `t3.micro`, private |

### Security VPC

| Resource | Name | CIDR / Configuration |
|---|---|---|
| VPC | `security_vpc` | `10.20.0.0/16` |
| Public subnet | `security_public_subnet` | `10.20.1.0/24` |
| Private subnet | `security_private_subnet` | `10.20.2.0/24` |
| GWLB subnet | `security_gwlb_subnet` | `10.20.3.0/24` |
| Internet Gateway | `security_igw` | Attached to security VPC |
| NAT Gateway | `security_nat_gateway` | In security public subnet |
| Security appliance | `security_appliance_ec2` | Ubuntu Server 24.04 LTS, `t3.small`, private |
| GWLB | `security_gwlb` | GENEVE listener UDP 6081 |
| Target group | `security_gwlb_target_group` | Instance target, GENEVE UDP 6081 |
| Endpoint service | `security_endpoint_service` | Acceptance required |

### EC2 and appliance configuration

| Item | Application EC2 | Security appliance |
|---|---|---|
| Name | `app_ec2` | `security_appliance_ec2` |
| OS | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Instance type | `t3.micro` | `t3.small` |
| Subnet | `app_private_subnet` | `security_private_subnet` |
| Public IP | Disabled | Disabled |
| IAM policy | `AmazonSSMManagedInstanceCore` | `AmazonSSMManagedInstanceCore` |
| Source/destination check | Default | Disabled |

---

## 6. 🚀 Hands-On Implementation

> Follow the phases in order. Do not add the final inspection routes until the endpoint connection has been accepted and the GWLB target is healthy. This avoids sending application traffic to an endpoint path that is not ready.

## 6.1 Create the Application VPC

Go to:

```text
AWS Console -> VPC -> Your VPCs -> Create VPC
```

Configure:

```text
Name: application_vpc
IPv4 CIDR: 10.10.0.0/16
IPv6: No IPv6 CIDR
Tenancy: Default
```

Create the VPC. Select it and enable both **DNS resolution** and **DNS hostnames** in its VPC settings.

### 📸 Screenshot — Application VPC

![Application VPC created](../screenshots/224-application_vpc_created.png)

**Screenshot:** `224-application_vpc_created.png`

## 6.2 Create the Security VPC

Create another VPC:

```text
Name: security_vpc
IPv4 CIDR: 10.20.0.0/16
IPv6: No IPv6 CIDR
Tenancy: Default
```

Enable DNS resolution and DNS hostnames. Leave the AWS default VPC and its route table untouched.

### 📸 Screenshot — Security VPC

![Security VPC created](../screenshots/225-security_vpc_created.png)

**Screenshot:** `225-security_vpc_created.png`

## 6.3 Create Application VPC Subnets

Go to:

```text
VPC -> Subnets -> Create subnet
```

Choose `application_vpc` and create these three subnets in `ap-south-1a`:

| Subnet name | IPv4 CIDR | Purpose |
|---|---|---|
| `app_public_subnet` | `10.10.1.0/24` | Application NAT Gateway |
| `app_private_subnet` | `10.10.2.0/24` | Application EC2 and SSM endpoint ENIs |
| `app_private_gwlbe_subnet` | `10.10.3.0/24` | Consumer GWLB endpoint |

Do not enable automatic public IPv4 assignment on the private or GWLBe subnets.

### 📸 Screenshot — Application Subnets

![Application VPC subnets](../screenshots/226-application_vpc_subnets.png)

**Screenshot:** `226-application_vpc_subnets.png`

## 6.4 Create Security VPC Subnets

Choose `security_vpc` and create the following subnets in `ap-south-1a`:

| Subnet name | IPv4 CIDR | Purpose |
|---|---|---|
| `security_public_subnet` | `10.20.1.0/24` | Security NAT Gateway |
| `security_private_subnet` | `10.20.2.0/24` | Security appliance and SSM endpoint ENIs |
| `security_gwlb_subnet` | `10.20.3.0/24` | Gateway Load Balancer subnet |

### 📸 Screenshot — Security Subnets

![Security VPC subnets](../screenshots/227-security_vpc_subnets.png)

**Screenshot:** `227-security_vpc_subnets.png`

## 6.5 Create Internet Gateways

Create two Internet Gateways:

```text
app_igw       -> attach to application_vpc
security_igw  -> attach to security_vpc
```

Console path:

```text
VPC -> Internet Gateways -> Create internet gateway
```

After creating each gateway, select it and choose **Actions -> Attach to a VPC**. Select the matching VPC.

An Internet Gateway provides the internet connection for the public subnet. The private EC2 instances do not attach directly to it.

## 6.6 Create the Six Route Tables

Go to:

```text
VPC -> Route Tables -> Create route table
```

Create these route tables in the matching VPC:

| Route table | VPC | Subnet association |
|---|---|---|
| `app_public_rt` | `application_vpc` | `app_public_subnet` |
| `app_private_rt` | `application_vpc` | `app_private_subnet` |
| `app_private_gwlbe_rt` | `application_vpc` | `app_private_gwlbe_subnet` |
| `security_public_rt` | `security_vpc` | `security_public_subnet` |
| `security_private_rt` | `security_vpc` | `security_private_subnet` |
| `security_gwlb_rt` | `security_vpc` | `security_gwlb_subnet` |

For each route table, open **Subnet associations -> Edit subnet associations**, select the matching subnet and save.

The automatic `local` route is retained in every route table.

### 📸 Screenshot — Application Route Tables and Associations

![Application route table associations](../screenshots/228-application_route_tables_associations.png)

**Screenshot:** `228-application_route_tables_associations.png`

### 📸 Screenshot — Security Route Tables and Associations

![Security route table associations](../screenshots/229-security_route_tables_associations.png)

**Screenshot:** `229-security_route_tables_associations.png`

## 6.7 Allocate Elastic IPs and Create NAT Gateways

Go to:

```text
VPC -> Elastic IPs -> Allocate Elastic IP address
```

Allocate two Elastic IPs.

Create the application NAT Gateway:

```text
Name: app_nat_gateway
Subnet: app_public_subnet
Connectivity type: Public
Elastic IP: first allocated EIP
```

Create the security NAT Gateway:

```text
Name: security_nat_gateway
Subnet: security_public_subnet
Connectivity type: Public
Elastic IP: second allocated EIP
```

Wait until both NAT Gateways show **Available**. NAT Gateways take time to provision; do not continue while their state is Pending.

### 📸 Screenshot — Application NAT Gateway

![Application NAT Gateway available](../screenshots/230-application_nat_gateway_available.png)

**Screenshot:** `230-application_nat_gateway_available.png`

### 📸 Screenshot — Security NAT Gateway

![Security NAT Gateway available](../screenshots/231-security_nat_gateway_available.png)

**Screenshot:** `231-security_nat_gateway_available.png`

## 6.8 Add the Initial Routes

Configure the routes that do not depend on the GWLB endpoint yet.

### `app_public_rt`

| Destination | Target |
|---|---|
| `10.10.0.0/16` | local (automatic) |
| `0.0.0.0/0` | `app_igw` |

### `app_private_rt`

Keep the automatic local route only at this stage. The default route to GWLBe is added later.

### `app_private_gwlbe_rt`

Keep the automatic local route only at this stage. The default route to the NAT Gateway is added later.

### `security_public_rt`

| Destination | Target |
|---|---|
| `10.20.0.0/16` | local (automatic) |
| `0.0.0.0/0` | `security_igw` |

### `security_private_rt`

| Destination | Target |
|---|---|
| `10.20.0.0/16` | local (automatic) |
| `0.0.0.0/0` | `security_nat_gateway` |

### `security_gwlb_rt`

Keep the automatic local route only.

## 6.9 Create the EC2 IAM Role

Go to:

```text
IAM -> Roles -> Create role
```

Select:

```text
Trusted entity: AWS service
Use case: EC2
Policy: AmazonSSMManagedInstanceCore
```

Create an EC2 role/instance profile that can be attached to both lab instances. The policy allows the SSM Agent to register and communicate with Systems Manager. Do not place access keys in either EC2 instance.

## 6.10 Create Security Groups

Create the following security groups.

### `app_ec2_sg`

VPC: `application_vpc`

- Inbound: no inbound rule is required for this lab.
- Outbound: allow outbound traffic for the lab.

### `app_ssm_endpoint_sg`

VPC: `application_vpc`

| Direction | Protocol | Port | Source / Destination |
|---|---|---:|---|
| Inbound | TCP | 443 | `app_ec2_sg` |
| Outbound | All | All | Allowed for this lab |

### `security_appliance_sg`

VPC: `security_vpc`

| Direction | Protocol | Port | Source / Destination |
|---|---|---:|---|
| Inbound | UDP | 6081 | `10.20.3.0/24` (GWLB subnet) |
| Inbound | TCP | 80 | `10.20.3.0/24` (GWLB subnet) |
| Outbound | All | All | Allowed for this lab |

UDP 6081 is GENEVE traffic. TCP 80 is used by the target group's health check.

### `security_ssm_endpoint_sg`

VPC: `security_vpc`

| Direction | Protocol | Port | Source / Destination |
|---|---|---:|---|
| Inbound | TCP | 443 | `security_appliance_sg` |
| Outbound | All | All | Allowed for this lab |

The default network ACL behavior can remain unchanged for this lab.

## 6.11 Create the SSM Interface Endpoints

Create two **Interface** endpoints in `application_vpc`:

```text
com.amazonaws.ap-south-1.ssm
com.amazonaws.ap-south-1.ssmmessages
```

Select `app_private_subnet`, associate `app_ssm_endpoint_sg`, and enable **Private DNS** for both endpoints.

Create the same two Interface endpoints in `security_vpc`:

```text
com.amazonaws.ap-south-1.ssm
com.amazonaws.ap-south-1.ssmmessages
```

Select `security_private_subnet`, associate `security_ssm_endpoint_sg`, and enable **Private DNS**.

Wait until all four endpoints are Available.

### 📸 Screenshot — Application SSM Endpoints

![Application SSM endpoints available](../screenshots/232-app_ssm_endpoints_available.png)

**Screenshot:** `232-app_ssm_endpoints_available.png`

### 📸 Screenshot — Security SSM Endpoints

![Security SSM endpoints available](../screenshots/233-security_ssm_endpoints_available.png)

**Screenshot:** `233-security_ssm_endpoints_available.png`

## 6.12 Launch the Application EC2

Go to:

```text
EC2 -> Instances -> Launch instances
```

Configure:

| Setting | Value |
|---|---|
| Name | `app_ec2` |
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | `t3.micro` |
| VPC | `application_vpc` |
| Subnet | `app_private_subnet` |
| Auto-assign public IP | Disabled |
| Security group | `app_ec2_sg` |
| IAM instance profile | EC2 role with `AmazonSSMManagedInstanceCore` |

Launch the instance. Do not assign a public IP.

## 6.13 Launch the Security Appliance EC2

Launch another instance:

| Setting | Value |
|---|---|
| Name | `security_appliance_ec2` |
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | `t3.small` |
| VPC | `security_vpc` |
| Subnet | `security_private_subnet` |
| Auto-assign public IP | Disabled |
| Security group | `security_appliance_sg` |
| IAM instance profile | EC2 role with `AmazonSSMManagedInstanceCore` |

After launch, disable source/destination checking:

```text
EC2 -> Instances -> select security_appliance_ec2
-> Actions -> Networking -> Change source/destination check
-> Stop (disable)
```

The appliance processes forwarded packets whose source/destination addresses are not its own. Source/destination checking must therefore be disabled for this appliance design.

## 6.14 Verify Both Instances in Systems Manager

Go to:

```text
Systems Manager -> Fleet Manager -> Managed nodes
```

Both instances should appear as managed/online. Open each EC2 instance and connect using **Connect -> Session Manager**.

If an instance does not register, check its IAM role, SSM Agent, endpoint state, endpoint security group TCP 443 rule, private DNS and subnet association before proceeding.

### 📸 Screenshot — Both EC2 Instances SSM Managed

![Private EC2 instances managed by SSM](../screenshots/234-private_ec2_instances_ssm_managed.png)

**Screenshot:** `234-private_ec2_instances_ssm_managed.png`

## 6.15 Install the AWS GWLB Tunnel Handler

Connect to `security_appliance_ec2` using Session Manager. The completed lab used the official **AWS GWLB Tunnel Handler v3.3** x86_64 release binary. Pinning the release and verifying its checksum makes the rebuild repeatable.

Install the utilities needed for downloading the handler and capturing packets:

```bash
sudo apt update
sudo apt install -y curl iproute2 tcpdump
```

Download the v3.3 binary:

```bash
cd /tmp

curl -fL \
  https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler/releases/download/v3.3/gwlbtun-linux-x86_64 \
  -o gwlbtun-linux-x86_64
```

Verify the SHA-256 checksum before installing it:

```bash
echo "c15729139c23a2476b65cef454375189e765ff5d03c9d0c1fd6735129666eeac  /tmp/gwlbtun-linux-x86_64" | sha256sum -c -
```

Expected result:

```text
/tmp/gwlbtun-linux-x86_64: OK
```

**Do not install the binary if checksum verification fails.**

Install it under `/usr/local/bin` and verify its version:

```bash
sudo install -o root -g root -m 755 \
  /tmp/gwlbtun-linux-x86_64 \
  /usr/local/bin/gwlbtun

/usr/local/bin/gwlbtun -h 2>&1 | head -n 3
```

Expected version line:

```text
AWS Gateway Load Balancer Tunnel Handler v3.3 (v3.3)
```

Official release: [AWS GWLB Tunnel Handler v3.3](https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler/releases/tag/v3.3).

## 6.16 Create the GWI-to-GWO Pass-Through Hooks

The handler creates tunnel interfaces dynamically:

- `gwi-*` — incoming decapsulated packets.
- `gwo-*` — packets sent back toward GWLB.

Create the hook directories:

```bash
sudo mkdir -p /opt/gwlbtun /etc/gwlbtun
```

Create the tunnel creation script:

```bash
sudo tee /opt/gwlbtun/create-passthrough.sh >/dev/null <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 4 ]]; then
    echo "Usage: $0 CREATE|DESTROY GWI GWO ENDPOINT_ID" >&2
    exit 2
fi

mode="$1"
in_if="$2"
out_if="$3"
endpoint_id="$4"

if [[ "$mode" != "CREATE" ]]; then
    echo "Unexpected mode for create hook: $mode" >&2
    exit 2
fi

echo "Setting up GWLB pass-through for endpoint $endpoint_id"
echo "Ingress: $in_if | Egress: $out_if"

/usr/sbin/sysctl -q "net.ipv4.conf.${in_if}.rp_filter=0"
/usr/sbin/sysctl -q \
    "net.ipv6.conf.${in_if}.router_solicitations=0" \
    "net.ipv6.conf.${out_if}.router_solicitations=0"

/usr/sbin/tc qdisc add dev "$in_if" ingress
/usr/sbin/tc filter add dev "$in_if" parent ffff: \
    protocol all prio 2 u32 match u32 0 0 \
    flowid 1:1 action mirred egress redirect dev "$out_if"

echo "Pass-through rules installed successfully"
SCRIPT
```

Create the tunnel cleanup script:

```bash
sudo tee /opt/gwlbtun/destroy-passthrough.sh >/dev/null <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 4 ]]; then
    echo "Usage: $0 DESTROY GWI GWO ENDPOINT_ID" >&2
    exit 2
fi

mode="$1"
in_if="$2"
out_if="$3"
endpoint_id="$4"

if [[ "$mode" != "DESTROY" ]]; then
    echo "Unexpected mode for destroy hook: $mode" >&2
    exit 2
fi

echo "Removing GWLB pass-through rules for endpoint $endpoint_id"
/usr/sbin/tc qdisc del dev "$in_if" ingress 2>/dev/null || true
echo "Pass-through cleanup completed"
SCRIPT
```

Set executable permissions:

```bash
sudo chmod 755 \
  /opt/gwlbtun/create-passthrough.sh \
  /opt/gwlbtun/destroy-passthrough.sh
```

The create hook disables reverse-path filtering on the incoming tunnel interface and installs a `tc` ingress redirect from GWI to GWO. This is the AWS sample-style pass-through approach used in the lab; it is not a full inspection engine by itself.

## 6.17 Configure and Start `gwlbtun`

Create the configuration directory and file used in the completed lab:

```bash
sudo mkdir -p /etc/gwlbtun
sudo tee /etc/gwlbtun/gwlbtun.yaml >/dev/null <<'YAML'
cmdnew: /opt/gwlbtun/create-passthrough.sh
cmddel: /opt/gwlbtun/destroy-passthrough.sh
port: "ens5:80"
interface:
  - ens5
YAML
```

What these settings mean:

| Setting | Meaning |
|---|---|
| `cmdnew` | Script executed when a tunnel is created |
| `cmddel` | Script executed when a tunnel is destroyed |
| `port: "ens5:80"` | Health check listener on physical interface `ens5`, TCP 80 |
| `interface: ens5` | GENEVE traffic is received on `ens5` |

Validate the effective configuration:

```bash
sudo /usr/local/bin/gwlbtun -f /etc/gwlbtun/gwlbtun.yaml --show-config
```

Create the systemd service:

```bash
sudo tee /etc/systemd/system/gwlbtun.service >/dev/null <<'SERVICE'
[Unit]
Description=AWS Gateway Load Balancer Tunnel Handler (gwlbtun)
Documentation=https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/gwlbtun -f /etc/gwlbtun/gwlbtun.yaml
Restart=on-failure
RestartSec=3
KillMode=mixed
TimeoutStopSec=90
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
SERVICE
```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gwlbtun
sudo systemctl status gwlbtun --no-pager -l
sudo journalctl -u gwlbtun -n 50 --no-pager
```

The status should show `active (running)`, with `ExecStart` using `/usr/local/bin/gwlbtun -f /etc/gwlbtun/gwlbtun.yaml`. The handler receives GENEVE traffic on `ens5` and exposes its TCP port 80 health endpoint to the GWLB target group. Confirm the health check responds before creating the target group:

Identify the appliance's private address on `ens5`:

```bash
ip -4 -br addr show ens5
```

Then test the health endpoint (replace the example address if your instance has a different private IP):

```bash
curl -i --max-time 5 http://10.20.2.175:80/
```

### 📸 Screenshot — Tunnel Handler Healthy

![GWLB tunnel handler health check](../screenshots/235-security_appliance_gwlbtun_healthy.png)

**Screenshot:** `235-security_appliance_gwlbtun_healthy.png`

## 6.18 Create the GWLB Target Group

Go to:

```text
EC2 -> Target Groups -> Create target group
```

Choose the Gateway Load Balancer target type/protocol configuration:

| Setting | Value |
|---|---|
| Target type | Instances |
| Name | `security-gwlb-tg` (Name tag: `security_gwlb_target_group`) |
| Protocol | GENEVE |
| Port | UDP 6081 |
| VPC | `security_vpc` |
| Health check protocol | TCP |
| Health check port | 80 |

Register `security_appliance_ec2` as the target. Create the target group and wait for the registered target to become **Healthy**.

### 📸 Screenshot — GWLB Target Healthy

![GWLB target group healthy](../screenshots/236-security_gwlb_target_healthy.png)

**Screenshot:** `236-security_gwlb_target_healthy.png`

## 6.19 Create the Gateway Load Balancer and Listener

Go to:

```text
EC2 -> Load Balancers -> Create Load Balancer
-> Gateway Load Balancer
```

Configure:

```text
Name: security-gwlb (Name tag: security_gwlb)
VPC: security_vpc
Subnet mapping: security_gwlb_subnet
IP address type: IPv4
```

Create a listener:

```text
Protocol: GENEVE
Port: UDP 6081
Forward to: security-gwlb-tg
```

Wait for the load balancer to become active.

### 📸 Screenshot — GWLB Listener Active

![GWLB listener active](../screenshots/237-security_gwlb_active_listener.png)

**Screenshot:** `237-security_gwlb_active_listener.png`

## 6.20 Create the GWLB Endpoint Service

Go to:

```text
VPC -> Endpoint Services -> Create endpoint service
```

Select the GWLB as the service provider. Configure:

```text
Name tag: security_endpoint_service
Acceptance required: Enabled
Supported IP address type: IPv4
Supported Availability Zone: ap-south-1a
Load balancer: security-gwlb
```

Create the endpoint service. Add the application AWS account as an allowed principal. This is the consumer account that owns `application_vpc`.

### 📸 Screenshot — Endpoint Service Available

![GWLB endpoint service available](../screenshots/238-security_endpoint_service_available.png)

**Screenshot:** `238-security_endpoint_service_available.png`

## 6.21 Create the Consumer GWLBe and Accept the Connection

In the application VPC account, go to:

```text
VPC -> Endpoints -> Create endpoint
```

Choose **Other endpoint services / Find service by name** (wording can vary), enter the generated service name from `security_endpoint_service`, and configure:

```text
Name tag: app_gwlb_endpoint
VPC: application_vpc
Subnet: app_private_gwlbe_subnet
IP address type: IPv4
```

Create the endpoint. Because acceptance is required, it will initially be pending.

Return to the security/provider account:

```text
VPC -> Endpoint Services -> security_endpoint_service
-> Endpoint connections -> select pending connection -> Accept
```

Wait until the endpoint connection is Accepted/Available. Do not add the final application routes before this point.

### 📸 Screenshot — Consumer Endpoint Accepted

![Application GWLBe connection accepted](../screenshots/239-app_gwlb_endpoint_accepted.png)

**Screenshot:** `239-app_gwlb_endpoint_accepted.png`

## 6.22 Add the Final Inspection Routes

Only after the GWLBe is accepted, add the final routes.

### `app_private_rt` — application subnet route table

Add:

| Destination | Target |
|---|---|
| `0.0.0.0/0` | `app_gwlb_endpoint` |

Application-originated internet traffic now enters the inspection path.

### `app_private_gwlbe_rt` — GWLBe subnet route table

Add:

| Destination | Target |
|---|---|
| `0.0.0.0/0` | `app_nat_gateway` |

After GWLB returns the inspected outbound request to the consumer endpoint, this route sends it to the NAT Gateway.

### `app_public_rt` — NAT Gateway public subnet route table

Add:

| Destination | Target |
|---|---|
| `10.10.2.0/24` | `app_gwlb_endpoint` |

This is the critical return-path route. When the NAT Gateway reverses the translation on a response, the destination is the private application subnet. The explicit `/24` route is more specific than the VPC's automatic `/16` local route, so the response is sent through the GWLBe for inspection.

The public route table must also retain:

| Destination | Target |
|---|---|
| `10.10.0.0/16` | local |
| `0.0.0.0/0` | `app_igw` |

### 📸 Screenshot — Final Application Route Tables

![Final application inspection routes](../screenshots/240-final_application_route_tables.png)

**Screenshot:** `240-final_application_route_tables.png`

---

## 7. 🔍 Validate the Complete Traffic Path

Run these checks after the final routes are installed. Use two Session Manager sessions on the security appliance if you need simultaneous packet captures.

## 7.1 Check the GENEVE Outer Packets on `ens5`

On `security_appliance_ec2`:

```bash
sudo tcpdump -ni ens5 udp port 6081
```

Now generate HTTPS traffic from `app_ec2` (step 7.4 below). The physical interface should show the outer GENEVE packets.

### 📸 Screenshot — GENEVE Outer Packets

![GENEVE outer packets on ens5](../screenshots/241-gwlb_geneve_outer_packets.png)

**Screenshot:** `241-gwlb_geneve_outer_packets.png`

## 7.2 Check the Decapsulated Packets on GWI

Identify the dynamic interfaces:

```bash
ip -br link
```

The handler creates interfaces with names beginning with:

```text
gwi-
gwo-
```

The suffix is generated dynamically and can differ when the tunnel is recreated. In this lab the GWI interface was:

```text
gwi-rimnthSGF2K
```

Capture packets on the actual GWI interface:

```bash
sudo tcpdump -ni gwi-rimnthSGF2K
```

Replace the example name with the name returned by `ip -br link` in your run.

### 📸 Screenshot — GWI Decapsulated Packets

![Decapsulated packets on GWI](../screenshots/242-gwlb_gwi_decapsulated_packets.png)

**Screenshot:** `242-gwlb_gwi_decapsulated_packets.png`

## 7.3 Check Packets on GWO

Capture on the matching GWO interface:

```bash
sudo tcpdump -ni gwo-rimnthSGF2K
```

Replace the example interface name with the actual GWO interface created for the tunnel.

Packets should be visible after the `tc` pass-through action redirects them from GWI to GWO. The tunnel handler then returns them through GWLB.

### 📸 Screenshot — GWO Packets

![Packets passed through GWO](../screenshots/243-gwlb_gwo_reencapsulated_packets.png)

**Screenshot:** `243-gwlb_gwo_reencapsulated_packets.png`

## 7.4 Test Outbound HTTPS from the Application EC2

Connect to `app_ec2` using Session Manager and run:

```bash
curl -I --connect-timeout 10 --max-time 20 https://example.com
```

Expected result from the successful lab:

```text
HTTP/2 200
```

This confirms that the application can establish an HTTPS connection through the inspection path and NAT Gateway.

### 📸 Screenshot — Outbound HTTPS Success

![Application outbound HTTPS success](../screenshots/244-app_ec2_outbound_https_success.png)

**Screenshot:** `244-app_ec2_outbound_https_success.png`

## 7.5 Verify the Return Path

On the security appliance, capture TCP 443 traffic on both tunnel interfaces. Use the actual interface names from `ip -br link`:

```bash
sudo tcpdump -ni gwi-rimnthSGF2K tcp port 443
```

In another Session Manager session:

```bash
sudo tcpdump -ni gwo-rimnthSGF2K tcp port 443
```

Then run the HTTPS test again from `app_ec2`:

```bash
curl -I --connect-timeout 10 --max-time 20 https://example.com
```

The original run showed response traffic such as:

```text
104.20.23.154:443 > 10.10.2.248:57686
Flags [S.]
```

This is an example of a server response headed back toward the application EC2. The exact server IP and client source port can change between requests.

The successful capture showed packets on both GWI and GWO and no packets dropped by the kernel during the capture.

### 📸 Screenshot — Return Path Verified

![GWLB return path packet capture](../screenshots/245-gwlb_return_path_verified.png)

**Screenshot:** `245-gwlb_return_path_verified.png`

---

## 8. 🚫 Demonstrate Packet Filtering with Linux `tc`

The appliance currently uses a pass-through rule at priority 2. We will temporarily add a priority 1 filter to drop HTTPS traffic from the application EC2. This demonstrates that traffic can be filtered at the appliance.

The application EC2 private IP observed during the lab was:

```text
10.10.2.248
```

If you rebuild the lab, check the new private IP in the EC2 console and replace it in the command below.

### 8.1 Add the Temporary Block Rule

Run on the security appliance. Replace the GWI interface name if it differs:

```bash
sudo tc filter add dev gwi-rimnthSGF2K parent ffff: \
  protocol ip pref 1 flower \
  src_ip 10.10.2.248 \
  ip_proto tcp \
  dst_port 443 \
  action drop
```

The filter matches IPv4 packets from the application EC2 using TCP destination port 443 and drops them. Priority `1` ensures this rule is evaluated before the pass-through redirect at priority `2`.

### 8.2 Check the Filter Counters

```bash
sudo tc -s filter show dev gwi-rimnthSGF2K parent ffff:
```

During the successful test, the blocking filter reported:

```text
Sent 600 bytes 10 pkt (dropped 10)
```

The exact counters depend on how many packets are generated. The important point is that the dropped-packet counter increases when the application tries HTTPS.

### 8.3 Verify HTTPS Is Blocked

On `app_ec2`:

```bash
curl -I --connect-timeout 10 --max-time 20 https://example.com
```

The request should time out while the block rule is installed.

### 📸 Screenshot — Appliance Firewall Block Test

![Temporary tc firewall block test](../screenshots/246-security_appliance_firewall_block_test.png)

**Screenshot:** `246-security_appliance_firewall_block_test.png`

### 8.4 Remove the Temporary Rule

Remove the rule immediately after the demonstration:

```bash
sudo tc filter del dev gwi-rimnthSGF2K parent ffff: protocol ip pref 1
```

Confirm it is gone:

```bash
sudo tc -s filter show dev gwi-rimnthSGF2K parent ffff:
```

The priority 2 pass-through rule should remain.

Run the HTTPS test again from `app_ec2`:

```bash
curl -I --connect-timeout 10 --max-time 20 https://example.com
```

Expected result:

```text
HTTP/2 200
```

This confirms the temporary filtering rule was removed and normal pass-through traffic is working again.

---

## 9. 🛠️ Troubleshooting

### GWLB Target Is Unhealthy

Check the handler:

```bash
sudo systemctl status gwlbtun --no-pager
```

Check the health endpoint on the appliance's `ens5` private IPv4 address. Identify the address first:

```bash
ip -4 -br addr show ens5
```

Then test it (replace the example IP with the current appliance private IP):

```bash
curl -i --max-time 5 http://10.20.2.175:80/
```

Verify the appliance security group allows TCP 80 from the GWLB subnet, the target group health check uses TCP 80, and the target is registered in the correct VPC.

### No GENEVE Packets on `ens5`

```bash
sudo tcpdump -ni ens5 udp port 6081
```

Verify the GWLB listener and target group use GENEVE UDP 6081, the appliance security group allows UDP 6081 from `10.20.3.0/24`, the endpoint connection is accepted, and application routes point to the GWLBe.

### GWI/GWO Interfaces Are Missing

```bash
ip -br link
```

The tunnel interfaces are created dynamically when the handler receives traffic for the endpoint. Generate traffic from `app_ec2` and check again.

### Packets Appear on GWI but Not GWO

```bash
sudo tc -s filter show dev <actual-gwi-interface> parent ffff:
```

Check that the ingress qdisc and priority 2 `mirred egress redirect` filter exist and that the redirect points to the matching GWO interface.

### GWLB Target Is Healthy but HTTPS Fails

Verify all three application routes:

| Route table | Destination | Target |
|---|---|---|
| `app_private_rt` | `0.0.0.0/0` | `app_gwlb_endpoint` |
| `app_private_gwlbe_rt` | `0.0.0.0/0` | `app_nat_gateway` |
| `app_public_rt` | `10.10.2.0/24` | `app_gwlb_endpoint` |

Also verify `app_public_rt` retains `0.0.0.0/0 -> app_igw` and the local route.

### SSM Does Not Connect

Verify the EC2 role has `AmazonSSMManagedInstanceCore`, both SSM interface endpoints are Available, Private DNS is enabled, and the endpoint security group permits inbound TCP 443 from the corresponding EC2 security group.

---

## 10. 🧹 Cleanup

These resources incur charges. Delete the lab when you finish practicing.

Recommended order:

1. Remove the temporary `tc` blocking rule if it is still installed.
2. Remove the final application inspection routes so no subnet points to an endpoint being deleted.
3. Delete `app_gwlb_endpoint` and wait for deletion to complete.
4. Delete the endpoint service connection/service in the provider VPC.
5. Delete the GWLB.
6. Delete the GWLB target group after it is no longer associated with the GWLB.
7. Terminate `app_ec2` and `security_appliance_ec2`.
8. Delete the four SSM interface endpoints.
9. Delete both NAT Gateways and wait until deleted.
10. Release both Elastic IPs after the NAT Gateways are deleted.
11. Detach and delete `app_igw` and `security_igw`.
12. Delete the six custom route tables (after removing subnet associations; do not delete the VPC main route tables).
13. Delete all six subnets.
14. Delete `application_vpc` and `security_vpc`.
15. Delete IAM roles/instance profiles and security groups created only for this lab, once no longer attached or in use.

**Do not delete the default VPC.** Check the EC2, VPC, Endpoint, Elastic IP and NAT Gateway consoles after cleanup to confirm billable resources are gone.

---

## 11. 📸 Screenshot Evidence — Complete Lab

The screenshots below are embedded at the relevant steps above. Keep the original filenames and place them in the repository's `screenshots/` directory.

| No. | Screenshot |
|---:|---|
| 224 | `224-application_vpc_created.png` |
| 225 | `225-security_vpc_created.png` |
| 226 | `226-application_vpc_subnets.png` |
| 227 | `227-security_vpc_subnets.png` |
| 228 | `228-application_route_tables_associations.png` |
| 229 | `229-security_route_tables_associations.png` |
| 230 | `230-application_nat_gateway_available.png` |
| 231 | `231-security_nat_gateway_available.png` |
| 232 | `232-app_ssm_endpoints_available.png` |
| 233 | `233-security_ssm_endpoints_available.png` |
| 234 | `234-private_ec2_instances_ssm_managed.png` |
| 235 | `235-security_appliance_gwlbtun_healthy.png` |
| 236 | `236-security_gwlb_target_healthy.png` |
| 237 | `237-security_gwlb_active_listener.png` |
| 238 | `238-security_endpoint_service_available.png` |
| 239 | `239-app_gwlb_endpoint_accepted.png` |
| 240 | `240-final_application_route_tables.png` |
| 241 | `241-gwlb_geneve_outer_packets.png` |
| 242 | `242-gwlb_gwi_decapsulated_packets.png` |
| 243 | `243-gwlb_gwo_reencapsulated_packets.png` |
| 244 | `244-app_ec2_outbound_https_success.png` |
| 245 | `245-gwlb_return_path_verified.png` |
| 246 | `246-security_appliance_firewall_block_test.png` |

---

## 12. 🎓 Interview Questions

### 1. What is AWS Gateway Load Balancer?

GWLB distributes network traffic to virtual appliances such as firewalls and IDS/IPS systems. It uses GENEVE encapsulation to deliver traffic to registered appliance targets.

### 2. Why do we use a Gateway Load Balancer Endpoint?

A GWLBe provides the consumer VPC with a route-table target for sending traffic to a GWLB service.

### 3. What is AWS PrivateLink in this architecture?

PrivateLink connects the application VPC (consumer) to the security VPC's endpoint service (provider) privately. It avoids the need for VPC Peering in this design.

### 4. What is GENEVE and which port does GWLB use?

GENEVE encapsulates the original packet inside an outer packet. GWLB sends this tunnel traffic over UDP port 6081.

### 5. What does `gwlbtun` do?

The handler receives GENEVE traffic, decapsulates the original packet onto GWI and returns processed packets from GWO through the GWLB tunnel.

### 6. What are GWI and GWO?

GWI is the incoming decapsulated tunnel interface. GWO is the outgoing tunnel interface used to return processed packets toward GWLB.

### 7. Why is source/destination checking disabled on the appliance?

The appliance handles transit traffic that is not addressed to the instance itself. Disabling the check allows it to process that forwarded traffic.

### 8. Why do we inspect the return traffic too?

The reverse packets belong to the same connection. Sending both directions through the appliance allows the inspection layer to observe the complete flow and is important for stateful inspection.

### 9. Why is there a `10.10.2.0/24` route in `app_public_rt`?

It is the more-specific return route. After the NAT Gateway reverses its translation, the destination is the private application subnet. The `/24` route sends that response through the GWLBe instead of relying only on the VPC `/16` local route.

### 10. What is the purpose of the temporary `tc` flower rule?

It matches traffic from the application EC2 to TCP destination port 443 and drops it. This demonstrates packet filtering on the appliance. Removing the rule restores the pass-through behavior.

### 11. Why did we use SSM Session Manager?

Both instances are private and have no public IP. Session Manager provides managed access through IAM and SSM connectivity without opening inbound SSH.

---

## 13. 🗣️ How to Explain This Lab in an Interview

"I built an AWS Gateway Load Balancer inspection architecture using two VPCs. The application EC2 instance was deployed in a private subnet, while a separate security VPC hosted a Linux appliance running the AWS GWLB Tunnel Handler. I exposed the GWLB through a PrivateLink endpoint service and connected the consumer VPC using a Gateway Load Balancer Endpoint. I configured route tables so both outbound HTTPS traffic and its return traffic traversed the appliance. On the appliance, `gwlbtun` handled GENEVE traffic and created GWI/GWO interfaces. Linux `tc` redirected packets between those interfaces. I verified the outer GENEVE packets, decapsulated packets, outbound HTTPS success and return path using `tcpdump` and `curl`. Finally, I added a temporary `tc` filter to block HTTPS from the application EC2 and removed it to restore connectivity."

---

## 14. ✅ Final Lab Result

The lab is considered successful when:

- Both VPCs and all six subnets are created.
- Both NAT Gateways are Available.
- Both private EC2 instances are managed through SSM.
- `gwlbtun` runs and its TCP 80 health check responds.
- The GWLB target is Healthy and the listener is active.
- The endpoint service is Available and the consumer endpoint is Accepted.
- The three final application inspection routes are present.
- GENEVE packets are visible on `ens5`.
- Decapsulated packets are visible on GWI and redirected packets on GWO.
- Application HTTPS returns `HTTP/2 200`.
- Return packets are visible through the appliance.
- The temporary `tc` filter drops matching HTTPS packets.
- Removing the filter restores HTTPS connectivity.

**Result:** An end-to-end GWLB inspection path was successfully created and validated, including the forward path, return path and a basic appliance packet-filtering demonstration.
