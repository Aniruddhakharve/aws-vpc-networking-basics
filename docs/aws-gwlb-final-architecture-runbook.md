# AWS Gateway Load Balancer — Final Architecture & Implementation Runbook

> **Document status:** Architecture reviewed and approved by the user  
> **Implementation status:** Not started — no resources for this new build have been created  
> **AWS Region:** Asia Pacific (Mumbai), `ap-south-1`  
> **Availability Zones:** One AZ, provisionally `ap-south-1a` (verify service/AZ support before provisioning)  
> **Screenshot numbering:** Start at `224`  
> **Purpose:** Persistent source of truth for continuing this lab across long conversations

---

## 0. Instructions for continuing this lab

This file is the source of truth. At the start of a new conversation, read this entire file before giving implementation instructions.

### Non-negotiable working rules

1. Do not change the approved architecture, CIDRs, resource naming, route design, or implementation sequence without first explaining the reason and getting the user's agreement.
2. Work interactively, one AWS Console step at a time. Give the user the current step, explain its purpose, and wait for **done** or a screenshot before moving on.
3. Do not dump multiple stages of AWS Console instructions at once.
4. Do not ask the user to repeat information already recorded here.
5. Never assume a resource was created, accepted, healthy, or deleted. Verify from the user's console screenshot or command output.
6. Before adding a route, identify its route table, associated subnet, destination, target, and purpose. Re-check the complete forward and return paths before saving.
7. Do not modify or delete the AWS default VPC or its main route table. The previous `aws_course_vpc` was deleted during the earlier lab cleanup; do not assume it still exists.
8. The user wants to plan first and provision only after architecture approval. That approval has already been given for the design in this document, but **AWS provisioning has not started**.
9. Keep screenshot names and numbering exactly as specified in Section 14. Give the screenshot filename immediately after the relevant verification step.
10. Keep an implementation status log in this document or in the conversation: mark each phase complete only after evidence is verified.
11. If an AWS service behavior or console option is uncertain, check current AWS documentation before advising a change. Do not improvise.
12. Cost matters. Identify billable services before provisioning, and perform cleanup in dependency order at the end.

### Current resume point

**Architecture approval is complete. Next action: pre-deployment review, then Phase 1 — create `application_vpc` and `security_vpc`.** Do not start by creating endpoints, EC2 instances, or route entries that depend on future resources.

---

## 1. Lab objective and scope

Build an end-to-end outbound traffic inspection path using:

- Two VPCs: `application_vpc` (consumer) and `security_vpc` (provider).
- AWS Gateway Load Balancer (GWLB) in the provider VPC.
- A Gateway Load Balancer Endpoint (GWLBe) in the consumer VPC, connected through AWS PrivateLink Endpoint Service.
- A private Ubuntu security appliance EC2 instance running the AWS GWLB Tunnel Handler (`gwlbtun`).
- GENEVE encapsulation over UDP port `6081` between GWLB and the appliance.
- NAT Gateway egress from the application VPC.
- Private Systems Manager (SSM) management for both EC2 instances.

### Traffic to inspect

Inspect **outbound internet traffic initiated by the private application EC2 instance, including its return responses**.

Do not allow unsolicited inbound internet-initiated connections to the application in this first lab.

### Learning outcomes

1. Understand consumer/provider VPC separation and PrivateLink Endpoint Service.
2. Understand GWLB target groups, listeners, health checks, and flow stickiness.
3. Observe GENEVE packets on UDP `6081`.
4. Understand `gwlbtun`, the `gwi-*` and `gwo-*` interfaces, and the appliance hook script.
5. Verify both directions of an application connection traverse the same inspection appliance.
6. Start with pass-through inspection, then demonstrate a firewall rule that blocks selected traffic.
7. Use AWS Console evidence, Session Manager, `tcpdump`, and `curl` to verify the full path.

### Explicit non-goals

- No inbound internet publishing of the application.
- No VPC peering or Transit Gateway.
- No multi-AZ/high-availability deployment in this first learning build.
- No production-grade appliance fleet or autoscaling.

### High-level architecture diagram

```mermaid
flowchart TB
    INTERNET((Internet))

    subgraph APP["application_vpc — 10.10.0.0/16"]
        APP_EC2["app_ec2\napp_private_subnet\n10.10.2.0/24"]
        APP_GWLBE["app_gwlb_endpoint\napp_private_gwlbe_subnet\n10.10.3.0/24"]
        APP_NAT["app_nat_gateway\napp_public_subnet\n10.10.1.0/24"]
        APP_IGW["app_igw"]
        APP_EC2 -->|"app_private_rt: default to GWLBe"| APP_GWLBE
        APP_GWLBE -->|"post-inspection: NAT"| APP_NAT
        APP_NAT --> APP_IGW
    end

    subgraph SEC["security_vpc — 10.20.0.0/16"]
        SERVICE["security_endpoint_service"]
        GWLB["security-gwlb\nsecurity_gwlb_subnet"]
        TG["security-gwlb-tg\nGENEVE UDP 6081"]
        APPLIANCE["security_appliance_ec2\nsecurity_private_subnet"]
        GWLB --> TG -->|"GENEVE"| APPLIANCE
        APPLIANCE -->|"processed flow returned to GWLB"| GWLB
        SERVICE --- GWLB
        SEC_NAT["security_nat_gateway\nsecurity_public_subnet"]
        SEC_IGW["security_igw"]
        APPLIANCE -. "package / management egress" .-> SEC_NAT --> SEC_IGW
    end

    APP_GWLBE <-->|"AWS PrivateLink"| SERVICE
    APP_IGW <-->|"internet request / response"| INTERNET
    INTERNET -. "return: app_public_rt route 10.10.2.0/24 to GWLBe" .-> APP_NAT
```

The diagram is logical rather than a literal AWS resource placement drawing. The exact subnet associations and route-table entries in Section 7 are authoritative.

---

## 2. Approved architecture decisions

| Decision | Approved choice |
|---|---|
| Region | `ap-south-1` (Mumbai) |
| Availability Zones | One AZ only, provisionally `ap-south-1a` |
| Consumer VPC | `application_vpc` |
| Provider VPC | `security_vpc` |
| Application EC2 | Private; no public IP; IAM role + SSM |
| Security appliance | Private; no public IP; IAM role + SSM |
| Application traffic | Outbound internet + return responses inspected |
| Appliance initial behavior | AWS sample pass-through hook; firewall blocking demonstration afterward |
| Internet egress | One NAT Gateway in each VPC (separate purposes) |
| Management | SSM Session Manager through interface endpoints; NAT used for package downloads/updates |
| IP version | IPv4 only for this lab |
| Default VPC | Leave untouched |

### Single-AZ clarification

One AZ is a deliberate learning-lab simplification, not an AWS requirement. GWLBe is zonal. The application subnet and GWLBe subnet must be separate subnets in the consumer AZ. In the provider AZ, the GWLB subnet and appliance subnet will also be separate for this design. Before creating resources, confirm that the selected AZ is available for the required GWLB and Endpoint Service/GWLBe path. If AWS does not offer the service in that AZ, stop and review the AZ choice before creating anything.

---

## 3. Naming convention — mandatory

Every resource belonging to `application_vpc` must start with `app_` or `app-` as required by AWS naming restrictions. Every resource belonging to `security_vpc` must start with `security_` or `security-`.

### Application VPC names

| Resource | Name / Name tag |
|---|---|
| VPC | `application_vpc` |
| Internet Gateway | `app_igw` |
| Public subnet | `app_public_subnet` |
| Private application subnet | `app_private_subnet` |
| Private GWLBe subnet | `app_private_gwlbe_subnet` |
| Public route table | `app_public_rt` |
| Private application route table | `app_private_rt` |
| GWLBe subnet route table | `app_private_gwlbe_rt` |
| NAT Gateway | `app_nat_gateway` |
| Application EC2 | `app_ec2` |
| Application EC2 security group | `app_ec2_sg` |
| SSM endpoint | `app_ssm_endpoint` |
| SSM Messages endpoint | `app_ssmmessages_endpoint` |
| SSM endpoint security group | `app_ssm_endpoint_sg` |
| Application IAM role | `app_ec2_role` |
| GWLBe (consumer endpoint) | `app_gwlb_endpoint` (Name tag) |

### Security VPC names

| Resource | Name / Name tag |
|---|---|
| VPC | `security_vpc` |
| Internet Gateway | `security_igw` |
| Public subnet | `security_public_subnet` |
| Private appliance subnet | `security_private_subnet` |
| GWLB subnet | `security_gwlb_subnet` |
| Public route table | `security_public_rt` |
| Private appliance route table | `security_private_rt` |
| GWLB subnet route table | `security_gwlb_rt` |
| NAT Gateway | `security_nat_gateway` |
| Security appliance EC2 | `security_appliance_ec2` |
| Appliance security group | `security_appliance_sg` |
| SSM endpoint | `security_ssm_endpoint` |
| SSM Messages endpoint | `security_ssmmessages_endpoint` |
| SSM endpoint security group | `security_ssm_endpoint_sg` |
| Appliance IAM role | `security_appliance_role` |
| GWLB | `security-gwlb` (Name tag: `security_gwlb`) |
| Target group | `security-gwlb-tg` (Name tag: `security_gwlb_tg`) |
| Listener | `security-gwlb-listener` (Name tag if supported) |
| Endpoint Service | `security_endpoint_service` (Name tag / console identifier) |

**AWS naming caveat:** Certain Elastic Load Balancing resource names, including GWLB and target groups, have stricter character rules and use hyphens. Use the hyphenated AWS resource name and the underscore-based `Name` tag where supported. AWS generates the actual VPC Endpoint Service name and endpoint IDs; preserve the `security_` / `app_` convention in their Name tags and document the generated IDs.

Do not use generic names such as `private-rt`, `temp-nat`, `endpoint-sg`, or `test-ec2` for resources in this lab.

---

## 4. Region, AZ, and CIDR plan

All resources are IPv4 and located in `ap-south-1`.

| VPC | CIDR | Role |
|---|---|---|
| `application_vpc` | `10.10.0.0/16` | Consumer / application traffic source |
| `security_vpc` | `10.20.0.0/16` | Provider / inspection service |

The CIDRs do not overlap each other or the default VPC CIDR `172.31.0.0/16`.

### `application_vpc` subnets

| Subnet | CIDR | AZ | Purpose |
|---|---|---|---|
| `app_public_subnet` | `10.10.1.0/24` | `ap-south-1a` | `app_nat_gateway` |
| `app_private_subnet` | `10.10.2.0/24` | `ap-south-1a` | `app_ec2` and app SSM endpoint ENIs |
| `app_private_gwlbe_subnet` | `10.10.3.0/24` | `ap-south-1a` | `app_gwlb_endpoint` |

### `security_vpc` subnets

| Subnet | CIDR | AZ | Purpose |
|---|---|---|---|
| `security_public_subnet` | `10.20.1.0/24` | `ap-south-1a` | `security_nat_gateway` |
| `security_private_subnet` | `10.20.2.0/24` | `ap-south-1a` | `security_appliance_ec2` and security SSM endpoint ENIs |
| `security_gwlb_subnet` | `10.20.3.0/24` | `ap-south-1a` | `security-gwlb` subnet mapping |

**Before provisioning:** confirm `ap-south-1a` availability for all required services in the account. Do not silently move only some resources to another AZ. If a change is necessary, re-evaluate all zonal resources and endpoint service support together.

### VPC attributes

Enable and verify for both VPCs:

- DNS resolution (`enableDnsSupport`).
- DNS hostnames (`enableDnsHostnames`).
- IPv4 CIDR as specified above.

---

## 5. Resource inventory

| Resource type | Quantity | Names / notes |
|---|---:|---|
| VPCs | 2 | `application_vpc`, `security_vpc` |
| Subnets | 6 | 3 per VPC |
| Internet Gateways | 2 | `app_igw`, `security_igw` |
| Custom route tables | 6 | Three per VPC |
| NAT Gateways | 2 | `app_nat_gateway`, `security_nat_gateway` |
| Elastic IPs for NAT | 2 | One per NAT Gateway |
| EC2 instances | 2 | `app_ec2`, `security_appliance_ec2` |
| EC2 IAM roles / instance profiles | 2 | `app_ec2_role`, `security_appliance_role` |
| Main EC2 security groups | 2 | `app_ec2_sg`, `security_appliance_sg` |
| SSM endpoint security groups | 2 | `app_ssm_endpoint_sg`, `security_ssm_endpoint_sg` |
| SSM interface endpoints | 4 | `ssm` and `ssmmessages` in each VPC |
| Gateway Load Balancer | 1 | `security-gwlb` |
| GWLB target group | 1 | `security-gwlb-tg` |
| GWLB listener | 1 | `security-gwlb-listener` |
| Endpoint Service | 1 | `security_endpoint_service` |
| Consumer GWLB Endpoint | 1 | `app_gwlb_endpoint` |

Conditional: create an `ec2messages` interface endpoint in a VPC only if the selected SSM Agent version/region behavior requires it. Verify from current AWS Systems Manager documentation and the agent version; do not create extra endpoints by default.

---

## 6. Internet Gateway and NAT Gateway design

### Application VPC

- Attach `app_igw` to `application_vpc`.
- Create `app_nat_gateway` in `app_public_subnet`.
- Allocate and associate one Elastic IP with `app_nat_gateway`.
- The public subnet route table `app_public_rt` sends `0.0.0.0/0` to `app_igw`.
- The application EC2 remains private and reaches the internet through the inspection path and `app_nat_gateway`.

### Security VPC

- Attach `security_igw` to `security_vpc`.
- Create `security_nat_gateway` in `security_public_subnet`.
- Allocate and associate one Elastic IP with `security_nat_gateway`.
- `security_appliance_ec2` remains private and uses this NAT Gateway for package downloads/updates when required.
- The security NAT Gateway is **not** the NAT Gateway used by application traffic.

**Cost note:** NAT Gateways, Elastic IPs (depending on AWS billing conditions), GWLB, GWLBe, interface endpoints, EC2, and data processing can incur charges. Check current Mumbai pricing before provisioning. Delete billable resources promptly after the lab and verify final states.

---

## 7. Route table design — approved baseline

Every VPC route table will retain its automatically created `local` route. Create and explicitly associate the six custom route tables below. Do not delete or modify either VPC's main route table as part of this lab.

### 7.1 Application VPC route tables

#### `app_public_rt`

Associated subnet: `app_public_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | VPC local routing |
| `10.10.2.0/24` | `app_gwlb_endpoint` | Force NAT-return traffic for the app subnet through inspection |
| `0.0.0.0/0` | `app_igw` | Public subnet internet route for NAT Gateway |

The specific `10.10.2.0/24` route is more specific than the VPC local route. It is intentional and is the key return-path route for the NAT-based egress inspection design.

#### `app_private_rt`

Associated subnet: `app_private_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | VPC local routing |
| `0.0.0.0/0` | `app_gwlb_endpoint` | Send application-originated internet traffic to inspection |

#### `app_private_gwlbe_rt`

Associated subnet: `app_private_gwlbe_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | Deliver post-inspection return traffic to the private application subnet |
| `0.0.0.0/0` | `app_nat_gateway` | Send post-inspection outbound traffic to NAT |

**Do not** point this route table's default route back to the GWLBe. That would create an incorrect route path.

### 7.2 Security VPC route tables

#### `security_public_rt`

Associated subnet: `security_public_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | `local` | VPC local routing |
| `0.0.0.0/0` | `security_igw` | Internet route for security NAT Gateway |

#### `security_private_rt`

Associated subnet: `security_private_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | `local` | VPC local routing |
| `0.0.0.0/0` | `security_nat_gateway` | Appliance package downloads/updates |

#### `security_gwlb_rt`

Associated subnet: `security_gwlb_subnet`.

| Destination | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | `local` | VPC-local GWLB/appliance communication |

No internet default route is planned for `security_gwlb_subnet`.

### Route dependency rules

Some targets do not exist at the beginning. Add routes only when their targets are available:

- The `app_private_gwlbe_rt` default route to `app_nat_gateway` can be added after the NAT Gateway is Available.
- The `security_private_rt` default route to `security_nat_gateway` can be added after the NAT Gateway is Available.
- The `app_private_rt` default route to `app_gwlb_endpoint` and the `app_public_rt` app-subnet route to `app_gwlb_endpoint` must be added only after the GWLBe has been created and accepted.
- Never leave the app's default route pointing at a non-existent, pending, or rejected endpoint.

### Route verification before application testing

Before launching the final traffic test, inspect all six route tables and verify:

1. Each subnet is explicitly associated with its intended route table.
2. Each route table contains its VPC local route.
3. App subnet default route points to the GWLBe.
4. GWLBe subnet default route points to the application NAT Gateway.
5. NAT/public subnet has `10.10.2.0/24` pointing to the GWLBe.
6. Both security private and public routes point to the correct security NAT/IGW.
7. No endpoint subnet default route points back to the GWLBe.

---

## 8. EC2 instances and IAM

| Setting | `app_ec2` | `security_appliance_ec2` |
|---|---|---|
| VPC | `application_vpc` | `security_vpc` |
| Subnet | `app_private_subnet` | `security_private_subnet` |
| OS | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Proposed instance type | `t3.micro` | `t3.small` |
| Public IP | Disabled | Disabled |
| IAM role | `app_ec2_role` | `security_appliance_role` |
| IAM managed policy | `AmazonSSMManagedInstanceCore` | `AmazonSSMManagedInstanceCore` |
| Administration | SSM Session Manager | SSM Session Manager |
| Security group | `app_ec2_sg` | `security_appliance_sg` |

The instance types are proposed learning-lab sizes, not a performance guarantee. Verify availability and cost in `ap-south-1` before launch. The appliance may require a larger instance if memory, build time, or traffic tests show that `t3.small` is insufficient.

### IAM requirements

- Create separate IAM roles and instance profiles for the two EC2 instances.
- Attach `AmazonSSMManagedInstanceCore` to each role.
- Verify the EC2 trust relationship permits `ec2.amazonaws.com` to assume the role.
- Attach the correct instance profile at launch.
- Do not launch either instance without its intended IAM role.

### EC2 settings

- No public IPv4 address.
- No inbound SSH rule.
- Use the intended private subnet and security group.
- Confirm SSM Agent is installed/running and instance appears as a managed node.
- Disable source/destination checking on `security_appliance_ec2` because it acts as a network appliance.

---

## 9. Systems Manager interface endpoints

Create two interface endpoints in each VPC for the initial design.

| VPC | Endpoint Name | Service name |
|---|---|---|
| Application | `app_ssm_endpoint` | `com.amazonaws.ap-south-1.ssm` |
| Application | `app_ssmmessages_endpoint` | `com.amazonaws.ap-south-1.ssmmessages` |
| Security | `security_ssm_endpoint` | `com.amazonaws.ap-south-1.ssm` |
| Security | `security_ssmmessages_endpoint` | `com.amazonaws.ap-south-1.ssmmessages` |

### Endpoint configuration

- Endpoint type: Interface.
- Enable Private DNS.
- Place endpoint ENIs in the appropriate VPC's private subnet, in the chosen AZ.
- Associate the appropriate VPC-local SSM endpoint security group.
- Endpoint security group inbound: TCP 443 from the corresponding EC2 security group.
- Ensure the instance role and SSM Agent are correctly configured.

The SSM endpoints are for management, not for the application's inspected internet traffic. VPC-local traffic to endpoint ENIs uses the local route and does not need to go through the GWLBe.

Check the SSM Agent version and the current AWS regional requirements before deciding whether an `ec2messages` endpoint is also required.

---

## 10. Security groups and network ACLs

Use stateful security groups. Leave default network ACL behavior unchanged (allow all inbound/outbound) for the initial lab so stateless NACL rules do not add unnecessary troubleshooting variables.

### Application VPC

#### `app_ec2_sg`

| Direction | Protocol / Port | Source / Destination | Rule |
|---|---|---|---|
| Inbound | None | None | No inbound rules |
| Outbound | All | `0.0.0.0/0` | Allow for this lab |

The application EC2 receives only responses for connections it initiates. It does not accept unsolicited inbound internet connections.

#### `app_ssm_endpoint_sg`

| Direction | Protocol / Port | Source / Destination | Rule |
|---|---|---|---|
| Inbound | TCP 443 | `app_ec2_sg` | Allow SSM HTTPS |
| Outbound | All | As required for stateful responses | Allow |

### Security VPC

#### `security_appliance_sg`

| Direction | Protocol / Port | Source / Destination | Rule |
|---|---|---|---|
| Inbound | UDP 6081 | `10.20.3.0/24` (`security_gwlb_subnet`) | GENEVE data traffic from GWLB subnet |
| Inbound | TCP 80 | `10.20.3.0/24` (`security_gwlb_subnet`) | GWLB target health checks |
| Outbound | All | `0.0.0.0/0` | Allow appliance return/management/package traffic |

Verify the actual GWLB health-check source behavior against current AWS guidance and observed traffic when implementing. Do not widen the source range without evidence.

#### `security_ssm_endpoint_sg`

| Direction | Protocol / Port | Source / Destination | Rule |
|---|---|---|---|
| Inbound | TCP 443 | `security_appliance_sg` | Allow SSM HTTPS |
| Outbound | All | As required for stateful responses | Allow |

### Other controls

- GWLB does not have a security group attached to it.
- Do not add inbound SSH to either EC2 security group.
- Confirm appliance source/destination check is disabled.
- Revisit security-group egress restrictions only after the basic traffic path works.

---

## 11. Gateway Load Balancer and PrivateLink

All provider-side names begin with `security_` (using hyphens in AWS fields that require them).

### Target group: `security-gwlb-tg`

| Setting | Value |
|---|---|
| Target type | Instances |
| Protocol | GENEVE |
| Port | UDP 6081 |
| VPC | `security_vpc` |
| Health-check protocol | TCP |
| Health-check port | 80 |
| Registered target | `security_appliance_ec2` |

Do not proceed until the appliance is registered and target health reports Healthy.

### Gateway Load Balancer: `security-gwlb`

- VPC: `security_vpc`.
- Subnet mapping: `security_gwlb_subnet` in the chosen AZ.
- Listener: forward to `security-gwlb-tg`.
- Verify GWLB state is Active.

### Endpoint Service: `security_endpoint_service`

- Associated load balancer: `security-gwlb`.
- Endpoint service type: Gateway Load Balancer.
- Acceptance required: Enabled.
- Allowed principal: the AWS account that owns `application_vpc`.
- Verify the service is Available and offers the selected AZ.
- Record the generated service name and service ID in the implementation log.

### Consumer endpoint: `app_gwlb_endpoint`

- VPC: `application_vpc`.
- Service: generated service name for `security_endpoint_service`.
- Subnet: `app_private_gwlbe_subnet`.
- IP address type: IPv4.
- Accept the connection from the provider side if acceptance is required.
- Verify endpoint state is Available/Accepted before adding routes that target it.
- Record the endpoint ID and AZ in the implementation log.

---

## 12. Security appliance and AWS GWLB Tunnel Handler

### Software

Use the official AWS sample repository:

- Repository: https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler
- Example scripts: https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler/tree/main/example-scripts
- Initial pass-through example: `example-scripts/create-passthrough.sh`

At implementation time, inspect the current repository README and release notes, choose a stable version, and pin that version/tag. Do not blindly build from an unpinned `main` branch or reuse old commands without checking the selected release's requirements.

### Tunnel interface behavior

For a GWLBe that sends traffic to the appliance, `gwlbtun` creates a pair of Linux TUN interfaces:

- `gwi-*`: receives original, decapsulated packets from GENEVE.
- `gwo-*`: packets sent out this interface are re-encapsulated and returned to GWLB through the same endpoint flow context.

The create hook connects the interfaces according to the selected processing mode. The destroy hook cleans up the corresponding interface configuration.

### Initial inspection behavior

- Start with the official AWS pass-through example hook (`create-passthrough.sh`) after confirming the selected repository version and its script behavior.
- Do not write a custom mirroring/forwarding hook before the upstream example has been tested.
- Do not assume that seeing packets on `gwi` proves successful forwarding; verify `gwo`, outer GENEVE return traffic, and the application response.
- After end-to-end pass-through works, add a controlled firewall rule to block a test destination/port and demonstrate inspection enforcement.

### Appliance OS/network requirements

- Enable IPv4 forwarding where required by the selected hook.
- Disable reverse-path filtering on the relevant `gwi-*` interface as documented by the upstream sample.
- Keep source/destination check disabled on the appliance ENI.
- Run the tunnel handler as a systemd service after configuration is verified.
- Health check must respond on TCP port 80.
- Restrict GENEVE receive interface to the appliance's intended ENI where supported by the selected handler version.

### Minimum Linux verification

Capture only when each test is relevant:

1. `systemctl status` for the tunnel-handler service.
2. Health check locally on TCP 80.
3. `ip -br link` to confirm `gwi-*` and `gwo-*` appear after traffic starts.
4. `tcpdump` on the ENI for UDP 6081 to see outer GENEVE packets.
5. `tcpdump` on `gwi-*` to see decapsulated application packets.
6. `tcpdump` on `gwo-*` to see packets being returned to GWLB.
7. Verify the returned outer GENEVE packets and application-level success.

Avoid repeated low-value commands/screenshots. Take a screenshot only when it proves a meaningful milestone.

---

## 13. End-to-end packet journey

### Outbound request

1. `app_ec2` initiates an HTTPS connection to a public destination such as `example.com`.
2. `app_private_rt` matches `0.0.0.0/0` and forwards the packet to `app_gwlb_endpoint`.
3. AWS PrivateLink carries the traffic from the consumer GWLBe to the provider GWLB Endpoint Service.
4. `security-gwlb` selects a healthy registered appliance according to GWLB flow handling and encapsulates the original packet in GENEVE over UDP 6081.
5. `security_appliance_ec2` receives the outer GENEVE packet. `gwlbtun` decapsulates the original packet onto `gwi-*`.
6. The selected pass-through hook forwards the packet through the appliance processing path toward `gwo-*`.
7. `gwlbtun` re-encapsulates it and returns it to GWLB in the same endpoint/flow context.
8. GWLB returns the inspected packet to `app_gwlb_endpoint`.
9. The route table associated with `app_private_gwlbe_subnet` sends post-inspection internet traffic to `app_nat_gateway`.
10. `app_nat_gateway` translates the source address; `app_igw` sends the traffic to the internet.

### Return response

1. The internet response reaches `app_igw` and then `app_nat_gateway`.
2. After NAT reverse translation, the destination is the private application address in `10.10.2.0/24`.
3. `app_public_rt` has the more-specific route `10.10.2.0/24 -> app_gwlb_endpoint`, so the return response re-enters the inspection path.
4. GWLB uses its flow handling to direct the response to the appliance selected for the flow.
5. `gwlbtun` decapsulates the response onto `gwi-*`; the appliance processes and returns it through `gwo-*`.
6. GWLB returns the inspected response through `app_gwlb_endpoint`.
7. The GWLBe subnet route table's `10.10.0.0/16 -> local` route delivers the response to `app_ec2`.

### Required symmetry

Both directions of the same application flow must traverse the same inspection appliance. A successful outbound request alone is not sufficient evidence. We must verify response packets are also visible through the appliance path.

---

## 14. Screenshot plan — start at number 224

Use the exact number and filename. Save screenshots in the lab's documentation folder. Provide the filename immediately after the command or console verification that produces the evidence.

| No. | Filename | Evidence |
|---:|---|---|
| 224 | `224-application_vpc_created.png` | Consumer VPC created with correct CIDR |
| 225 | `225-security_vpc_created.png` | Provider VPC created with correct CIDR |
| 226 | `226-application_vpc_subnets.png` | Three application VPC subnets and CIDRs |
| 227 | `227-security_vpc_subnets.png` | Three security VPC subnets and CIDRs |
| 228 | `228-application_route_tables_associations.png` | Application subnet-to-route-table associations |
| 229 | `229-security_route_tables_associations.png` | Security subnet-to-route-table associations |
| 230 | `230-application_nat_gateway_available.png` | Application NAT Gateway Available |
| 231 | `231-security_nat_gateway_available.png` | Security NAT Gateway Available |
| 232 | `232-app_ssm_endpoints_available.png` | Application SSM endpoints Available |
| 233 | `233-security_ssm_endpoints_available.png` | Security SSM endpoints Available |
| 234 | `234-private_ec2_instances_ssm_managed.png` | Both private EC2 instances visible as SSM managed nodes |
| 235 | `235-security_appliance_gwlbtun_healthy.png` | Tunnel handler running and TCP 80 health check responding |
| 236 | `236-security_gwlb_target_healthy.png` | GWLB target group shows healthy appliance |
| 237 | `237-security_gwlb_active_listener.png` | GWLB Active with listener forwarding to target group |
| 238 | `238-security_endpoint_service_available.png` | Endpoint Service Available, correct GWLB association and AZ |
| 239 | `239-app_gwlb_endpoint_accepted.png` | Consumer endpoint Accepted/Available |
| 240 | `240-final_application_route_tables.png` | Final consumer route tables including endpoint routes |
| 241 | `241-gwlb_geneve_outer_packets.png` | Outer UDP 6081 GENEVE packets on appliance ENI |
| 242 | `242-gwlb_gwi_decapsulated_packets.png` | Original application packets on `gwi-*` |
| 243 | `243-gwlb_gwo_reencapsulated_packets.png` | Processed packets on `gwo-*` and returned GENEVE traffic |
| 244 | `244-app_ec2_outbound_https_success.png` | `curl`/HTTPS succeeds from private application EC2 |
| 245 | `245-gwlb_return_path_verified.png` | Evidence that response traffic also traverses appliance |
| 246 | `246-security_appliance_firewall_block_test.png` | Controlled firewall block demonstration |

Screenshots 241–245 should prove the full packet journey, not merely that the resources exist. Screenshot 246 is optional if the firewall-block demonstration is completed.

---

## 15. Implementation phases and gates

Follow this order. Do not skip ahead.

| Phase | Work | Completion gate |
|---:|---|---|
| 0 | Pre-deployment review: confirm AZ availability, account/region, cost, CIDRs, naming, and no resource conflicts | User confirms; no resources created yet |
| 1 | Create `application_vpc` and `security_vpc`; enable DNS attributes | Both VPCs visible with correct CIDRs |
| 2 | Create all six subnets in the selected AZ | All names/CIDRs/AZs verified |
| 3 | Create and attach both IGWs | Both attached to correct VPCs |
| 4 | Create six custom route tables and explicitly associate all six subnets | Every association verified; local routes intact |
| 5 | Allocate EIPs and create both NAT Gateways | Both NATs show Available |
| 6 | Add preliminary public/private management routes; do not add endpoint-dependent routes yet | Route targets exist and tables verified |
| 7 | Create IAM roles and instance profiles | Trust and SSM policy verified |
| 8 | Create EC2 and endpoint security groups | Inbound/outbound rules verified |
| 9 | Create four SSM interface endpoints with Private DNS | Endpoints Available; SG rules verified |
| 10 | Launch both private EC2 instances with correct instance profiles | No public IP; correct VPC/subnet/SG/role verified |
| 11 | Verify Session Manager access to both instances | Both are SSM managed and accessible |
| 12 | Install and configure pinned AWS `gwlbtun` release and official pass-through hook | Service starts; TCP 80 health check works |
| 13 | Create GENEVE target group, register appliance | Target is Healthy |
| 14 | Create GWLB and listener | GWLB Active; listener forwards correctly |
| 15 | Create endpoint service, allow consumer account | Endpoint service Available; selected AZ supported |
| 16 | Create consumer GWLBe in `app_private_gwlbe_subnet`; accept it | Endpoint Accepted/Available |
| 17 | Add final endpoint-dependent application routes | All six route tables rechecked |
| 18 | Generate controlled outbound application traffic | Outer GENEVE and `gwi` packets observed |
| 19 | Verify appliance return path and app HTTPS | `gwo`, outer return packets, and app response verified |
| 20 | Add a controlled firewall rule and demonstrate block behavior | Allowed and blocked tests behave as expected |
| 21 | Capture final evidence and document results | Screenshot set complete; implementation status recorded |
| 22 | Cleanup resources in dependency order | No lab-created billable resources remain |

### Important route timing

Do not point the application subnet default route to the GWLBe until the endpoint is Accepted/Available. Do not create the NAT return route to the GWLBe until the GWLBe exists. This avoids a broken route target during build stages.

---

## 16. Verification checklist — definition of done

### AWS control plane

- [ ] Both VPCs exist with correct non-overlapping CIDRs.
- [ ] All six subnets exist in the approved AZ and with correct names/CIDRs.
- [ ] Both IGWs are attached to the correct VPCs.
- [ ] Both NAT Gateways are Available and use the correct public subnets/EIPs.
- [ ] All six route tables have correct associations and routes.
- [ ] Both EC2 instances have correct subnet, SG, IAM role, and no public IP.
- [ ] Both EC2 instances appear as SSM managed nodes.
- [ ] Both VPCs have the intended SSM interface endpoints and Private DNS.
- [ ] `security-gwlb-tg` target is Healthy.
- [ ] `security-gwlb` is Active with the correct listener.
- [ ] `security_endpoint_service` is Available and supports the selected AZ.
- [ ] `app_gwlb_endpoint` is Accepted/Available.

### Appliance/data plane

- [ ] `gwlbtun` service is active.
- [ ] TCP 80 health check responds.
- [ ] Outer GENEVE packets arrive on appliance ENI over UDP 6081.
- [ ] `gwi-*` shows decapsulated application packets.
- [ ] `gwo-*` shows packets being returned to GWLB.
- [ ] Outer GENEVE return traffic is observed.
- [ ] Return response packets traverse the appliance for the same flow.

### Application

- [ ] `curl -I --connect-timeout 10 --max-time 20 https://example.com` succeeds from `app_ec2`.
- [ ] A controlled firewall rule can block the chosen test traffic.
- [ ] Removing the test block restores allowed connectivity.

Do not mark the lab complete based only on target health or outbound SYN packets. Require end-to-end application success and evidence of the return path.

---

## 17. Cleanup plan

Perform cleanup only after the user explicitly requests it or the lab is complete. Confirm each resource before deleting it. Use the exact resource IDs and VPC association; never delete the default VPC or its main route table.

Recommended dependency-aware order:

1. Stop test traffic and remove endpoint-dependent routes from `app_private_rt` and `app_public_rt` if needed to avoid active traffic through the endpoint.
2. Delete `app_gwlb_endpoint` and confirm it is Deleted.
3. Delete the provider Endpoint Service after no endpoint connections remain.
4. Delete the GWLB listener, GWLB, and target group in dependency order.
5. Terminate `app_ec2` and `security_appliance_ec2`.
6. Delete SSM interface endpoints in both VPCs.
7. Delete both NAT Gateways; wait until state is Deleted.
8. Release Elastic IPs that are no longer associated or needed.
9. Delete security groups only after ENIs/endpoints/instances using them are gone.
10. Detach and delete the two lab-created IGWs.
11. Delete lab route tables after subnet associations are removed; do not delete VPC main route tables.
12. Delete the six lab subnets.
13. Delete `application_vpc` and `security_vpc` only if the user explicitly wants the VPCs removed.
14. Verify no lab-created EC2, GWLB, endpoint, NAT Gateway, EIP, or interface endpoint remains billable.

Never delete resources merely because their names look unfamiliar. Verify VPC IDs, tags, and dependencies first.

---

## 18. Cost controls

The main recurring/usage-based cost contributors are:

- Two NAT Gateways and their data processing.
- Two Elastic IPs associated with NAT Gateways (check current AWS pricing/billing rules).
- One GWLB and one GWLBe, plus data processing.
- Four SSM interface endpoints (hourly and data processing charges).
- Two EC2 instances and EBS volumes.
- Data transfer charges where applicable.

Before Phase 1, review current AWS pricing for `ap-south-1` and confirm the expected lab duration. During implementation, avoid leaving NAT Gateways, GWLB, endpoints, or EC2 instances running after the session. At cleanup, wait for NAT deletion and release unused EIPs.

---

## 19. Reference documentation

Use current AWS documentation at implementation time. These links are the starting references used to prepare this design:

- AWS GWLB getting started and routing: https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/getting-started.html
- AWS GWLB getting started with AWS CLI: https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/getting-started-cli.html
- AWS Gateway Load Balancer overview: https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html
- AWS PrivateLink / VPC endpoint documentation: https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html
- AWS Systems Manager VPC endpoints: https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html
- AWS GWLB Tunnel Handler repository: https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler
- AWS GWLB Tunnel Handler example scripts: https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler/tree/main/example-scripts
- AWS pass-through example hook: https://github.com/aws-samples/aws-gateway-load-balancer-tunnel-handler/blob/main/example-scripts/create-passthrough.sh

### Documentation discipline

If an AWS console option, route target, endpoint behavior, or tunnel-handler script has changed, verify the current official documentation and update this runbook only after discussing the change with the user. Do not silently diverge from the approved plan.

---

## 20. Implementation progress log

Update this section as the lab progresses. Keep resource IDs, final AZ, IP addresses, and verification evidence here so a new conversation can resume without reconstructing state from memory.

| Phase | Status | Notes / resource IDs |
|---:|---|---|
| Architecture approval | **Complete** | User reviewed and approved the architecture |
| 0. Pre-deployment review | Not started | Confirm AZ/service support, pricing, and account/region |
| 1. VPC creation | Not started | No new lab VPCs created |
| 2. Subnets | Not started | — |
| 3. Internet Gateways | Not started | — |
| 4. Route tables | Not started | — |
| 5. NAT Gateways/EIPs | Not started | — |
| 6. Preliminary routes | Not started | — |
| 7. IAM | Not started | — |
| 8. Security groups | Not started | — |
| 9. SSM endpoints | Not started | — |
| 10. EC2 instances | Not started | — |
| 11. SSM validation | Not started | — |
| 12. Tunnel handler | Not started | Pin release/version and hook checksum/path |
| 13. Target group | Not started | — |
| 14. GWLB/listener | Not started | — |
| 15. Endpoint Service | Not started | Record generated service ID/name |
| 16. Consumer GWLBe | Not started | Record endpoint ID and acceptance state |
| 17. Final endpoint routes | Not started | Verify all route tables |
| 18. Outbound data-plane test | Not started | — |
| 19. Return-path test | Not started | — |
| 20. Firewall demonstration | Not started | — |
| 21. Documentation/evidence | Not started | Screenshot sequence 224–246 |
| 22. Cleanup | Not started | Verify all lab resources removed |

**Current next step:** Phase 0 — pre-deployment review. No AWS resource creation until this check is complete and the user explicitly asks to begin.
