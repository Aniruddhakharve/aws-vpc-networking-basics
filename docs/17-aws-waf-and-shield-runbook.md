# AWS WAF and Shield Lab — Master Implementation Runbook

## 1. Project Objective

Build a practical, production-minded AWS WAF lab to understand how AWS WAF protects an internet-facing Application Load Balancer (ALB) and its backend application servers.

The lab will demonstrate:

- AWS VPC networking.
- Public and private subnet architecture.
- Internet Gateway and temporary NAT Gateway.
- Security Group chaining.
- Private EC2 instance management using AWS Systems Manager (SSM).
- Application Load Balancer and Target Groups.
- AWS WAF Protection Pack (Web ACL).
- IP-based blocking using an IP Set.
- AWS Managed Core Rule Set (CRS).
- WAF metrics and sampled requests.
- End-to-end traffic testing.
- Resource cleanup and cost control.

**Primary objective:** Understand how WAF filters incoming HTTP requests before they reach backend application servers.

---

## 2. Mandatory Implementation Rules

These rules must be followed throughout the lab.

1. Follow this document sequentially.
2. Complete only one implementation step at a time.
3. Explain the purpose of each AWS resource before creating it.
4. Explain why a particular configuration is selected and why alternatives are not selected.
5. Wait for the user to confirm completion before proceeding to the next step.
6. Never assume that an AWS resource was created successfully.
7. Verify every important configuration using the AWS Console, AWS CLI, or appropriate validation command.
8. Do not invent AWS console options, resource properties, commands, or service capabilities.
9. Verify changing AWS service behavior against current official AWS documentation.
10. If a configuration fails, troubleshoot the current step before continuing.
11. Do not create resources without the user's explicit approval.
12. Do not silently change the approved architecture.
13. Explain potential AWS charges before creating billable resources.
14. Do not expose credentials, secret values, access keys, or sensitive configuration in screenshots or documentation.
15. Record completed steps and important resource IDs where useful.
16. Never claim that the lab has been tested in AWS if it has only been validated in a local sandbox.

### Pre-lab validation requirement

Before creating real AWS resources:

- Review the entire architecture.
- Validate subnet CIDRs and Availability Zone placement.
- Validate route-table requirements.
- Validate Security Group references and traffic flow.
- Validate SSM connectivity requirements.
- Validate temporary NAT Gateway requirements.
- Validate ALB target group and health-check configuration.
- Validate WAF Protection Pack configuration.
- Review the complete test plan.
- Identify possible service limitations and cost implications.

Use local sandbox validation wherever technically possible. Clearly distinguish local tests, configuration checks, and actual AWS integration tests.

---

## 3. Approved Architecture

### AWS Region

- Region: Asia Pacific (Mumbai)
- Region code: `ap-south-1`

### VPC Configuration

| Component | Configuration |
|---|---|
| VPC Name | `waf-lab-vpc` |
| IPv4 CIDR | `10.30.0.0/16` |
| IPv6 | Not required |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

### Subnet Design

| Subnet | CIDR | Availability Zone | Type |
|---|---|---|---|
| Public Subnet A | `10.30.1.0/24` | `ap-south-1a` | Public |
| Public Subnet B | `10.30.2.0/24` | `ap-south-1b` | Public |
| Private Subnet A | `10.30.11.0/24` | `ap-south-1a` | Private |
| Private Subnet B | `10.30.12.0/24` | `ap-south-1b` | Private |

Confirm that the selected Availability Zones are available in the account and region before creating the subnets.

### High-Level Traffic Flow

```text
                       Internet
                          |
                          |
                   Internet Gateway
                          |
              Internet-facing ALB
                 Public Subnet A
                 Public Subnet B
                          |
                     AWS WAF
                 Protection Pack
                          |
                   ALB Listener
                     HTTP :80
                          |
                ALB Security Group
                          |
                 Backend Security
                       Group
                          |
              -----------------------
              |                     |
         Backend A             Backend B
         Private EC2            Private EC2
         Apache :80             Apache :80
         Private A              Private B
              |                     |
              -----------------------
                          |
                    VPC Networking
```

AWS WAF is associated with the ALB. It inspects incoming requests before they are forwarded to the backend targets.

### Important Security Principle

Backend EC2 instances must not be directly accessible from the public Internet.

Expected traffic path:

```text
Internet
   |
   v
ALB + AWS WAF
   |
   v
Backend EC2 instances
```

---

## 4. Security Group Design

We will use three Security Groups.

### 4.1 ALB Security Group

Name: `waf-alb-sg`

Inbound:

| Protocol | Port | Source |
|---|---|---|
| TCP | 80 | `0.0.0.0/0` |

Outbound:

| Protocol | Port | Destination |
|---|---|---|
| TCP | 80 | `waf-app-sg` |

### 4.2 Backend Application Security Group

Name: `waf-app-sg`

Inbound:

| Protocol | Port | Source | Purpose |
|---|---|---|---|
| TCP | 80 | `waf-alb-sg` | Allow HTTP traffic from ALB to Apache |

Outbound:

| Protocol | Port | Destination | When | Purpose |
|---|---|---|---|---|
| TCP | 443 | `waf-ssm-endpoint-sg` | Permanent during lab | SSM Agent communication with SSM interface endpoints |
| TCP | 80 | `0.0.0.0/0` | Temporary | HTTP package downloads through NAT Gateway |
| TCP | 443 | `0.0.0.0/0` | Temporary | HTTPS package downloads through NAT Gateway |

**Important:**

- Temporary outbound TCP 80 and TCP 443 rules are required for Apache package installation.
- Remove these two temporary Internet-bound outbound rules after Apache is installed and verified on both instances.
- Retain outbound TCP 443 to `waf-ssm-endpoint-sg`.
- Do not add inbound TCP 443 to `waf-app-sg` for SSM. The SSM Agent initiates outbound HTTPS connections.
- Security Groups are stateful, so response traffic for permitted connections is automatically allowed.
- Do not permit inbound SSH from the Internet.

---

## 5. Implementation Phases

## Phase 0 — Pre-Lab Architecture and Sandbox Validation

Before creating AWS resources:

- [ ] Review the complete architecture.
- [ ] Verify all subnet CIDRs.
- [ ] Verify Availability Zone placement.
- [ ] Review public and private route-table requirements.
- [ ] Validate Security Group chaining.
- [ ] Validate SSM endpoint requirements.
- [ ] Validate IAM instance profile requirements.
- [ ] Validate temporary NAT Gateway workflow.
- [ ] Validate Apache installation procedure.
- [ ] Validate ALB and Target Group configuration.
- [ ] Validate WAF rule configuration.
- [ ] Review test cases and expected responses.
- [ ] Review resource cleanup procedure.
- [ ] Estimate AWS resource costs.

Do not begin AWS implementation until the pre-lab review is complete.

## Phase 1 — Create the VPC

Create:

- [ ] `waf-lab-vpc`
- [ ] CIDR `10.30.0.0/16`
- [ ] DNS resolution enabled.
- [ ] DNS hostnames enabled.

Validation:

- Confirm the VPC exists.
- Confirm its CIDR.
- Confirm its DNS settings.
- Record its VPC ID.

## Phase 2 — Create Four Subnets

Create the two public and two private subnets listed in the architecture.

Validation:

- [ ] All four subnets exist.
- [ ] Each subnet has the correct CIDR.
- [ ] Each subnet belongs to the correct Availability Zone.
- [ ] No overlapping CIDR blocks.
- [ ] Public and private subnet names are correct.

Do not configure routes yet.

## Phase 3 — Internet Gateway and Public Routing

Create and attach:

- [ ] Internet Gateway: `waf-lab-igw`
- [ ] Public Route Table: `waf-public-rt`

Public route:

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | Internet Gateway |

Associate the public route table with both public subnets.

Validation:

- Confirm Internet Gateway attachment.
- Confirm the default route points to the correct Internet Gateway.
- Confirm both public subnet associations.

## Phase 4 — Private Routing and Temporary NAT Gateway

Create:

- [ ] Temporary NAT Gateway in Public Subnet A.
- [ ] Allocate and associate an Elastic IP.
- [ ] Private Route Table: `waf-private-rt`.

Temporary private route:

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | Temporary NAT Gateway |

Associate the private route table with both private subnets.

Important:

- NAT Gateway must be in a public subnet.
- Its public subnet must have a route to the Internet Gateway.
- Private instances must not receive public IPv4 addresses.
- Wait until the NAT Gateway is available before using it.

Validation:

- Confirm NAT Gateway status is Available.
- Confirm Elastic IP association.
- Confirm private route points to the NAT Gateway.
- Confirm public route points to the Internet Gateway.

**Cost warning:** NAT Gateways incur hourly and data-processing charges. They are temporary resources in this lab.

## Phase 5 — IAM Role and SSM Preparation

Create an EC2 IAM role and instance profile.

Required permissions:

- AWS-managed `AmazonSSMManagedInstanceCore` policy, or an appropriately scoped equivalent.

Validate current AWS Systems Manager requirements before implementation.

Prepare SSM interface endpoints in the private VPC.

Primary endpoint candidates:

- `com.amazonaws.ap-south-1.ssm`
- `com.amazonaws.ap-south-1.ssmmessages`

Check whether `com.amazonaws.ap-south-1.ec2messages` is required for the selected operating system, SSM Agent version, and current regional support.

Requirements:

- [ ] Create the `ssm` and `ssmmessages` interface endpoints in `ap-south-1`.
- [ ] Check whether `ec2messages` is required for the selected SSM Agent version and current regional support.
- [ ] Enable Private DNS for the endpoints.
- [ ] Attach `waf-ssm-endpoint-sg` to the endpoint network interfaces.
- [ ] Endpoint Security Group inbound: TCP 443 from `waf-app-sg`.
- [ ] Backend Security Group outbound: TCP 443 to `waf-ssm-endpoint-sg`.
- [ ] No inbound TCP 443 rule is required on `waf-app-sg` for SSM.
- [ ] Review endpoint subnet placement and Availability Zone coverage.
- [ ] Attach the EC2 IAM instance profile with required Systems Manager permissions.
- [ ] Verify that the selected Ubuntu AMI has a running, supported SSM Agent.
- [ ] Verify VPC DNS support and DNS hostnames are enabled.

SSM Agent initiates HTTPS connections to the interface endpoints. The endpoint Security Group must allow inbound TCP 443 from the managed instances.

Security Groups are stateful, so response traffic is automatically allowed.

Validate current AWS documentation for endpoint requirements before creating them.

## Phase 6 — Create Two Private Backend EC2 Instances

Create two backend instances:

| Setting | Backend A | Backend B |
|---|---|---|
| Name | `waf-backend-a` | `waf-backend-b` |
| Subnet | Private Subnet A | Private Subnet B |
| Security Group | `waf-app-sg` | `waf-app-sg` |
| Public IPv4 | Disabled | Disabled |
| Inbound SSH | Not allowed | Not allowed |
| Instance Profile | WAF lab SSM role | WAF lab SSM role |

Use an appropriate supported Ubuntu AMI.

Select a cost-effective instance type after checking current regional availability and pricing.

Validation:

- [ ] Both EC2 instances are running.
- [ ] Neither instance has a public IPv4 address.
- [ ] Both use the correct private subnet.
- [ ] Both use the correct Security Group.
- [ ] Both have the expected IAM instance profile.

## Phase 7 — Install Apache Using Temporary NAT Gateway

This phase must be completed before removing the NAT Gateway.

Connect to both backend instances through AWS Systems Manager Session Manager.

Do not use SSH.

On each instance:

1. Verify SSM connectivity.
2. Check operating system details.
3. Verify outbound package repository connectivity.
4. Confirm temporary outbound TCP 80 and TCP 443 rules exist on `waf-app-sg` and the private default route points to the available NAT Gateway.
5. Update package indexes.
6. Install Apache.
7. Enable and start Apache.
8. Verify Apache service status.
9. Verify the local HTTP response.

Use unique response content:

Backend A:

```bash
echo "Backend A - AWS WAF Lab" | sudo tee /var/www/html/index.html
```

Backend B:

```bash
echo "Backend B - AWS WAF Lab" | sudo tee /var/www/html/index.html
```

Verify:

```bash
sudo systemctl status apache2
curl http://localhost
```

Also verify that the application listens on TCP port 80.

### Mandatory NAT Gateway Removal

**The temporary NAT Gateway must be removed after Apache installation and verification.**

Do not leave it running for the remainder of the lab.

Removal sequence:

1. Confirm Apache is installed on both backend instances.
2. Confirm Apache is enabled and running on both instances.
3. Confirm local HTTP responses work on both instances.
4. Confirm SSM Session Manager still works through the interface endpoints.
5. Remove temporary outbound TCP 80 and TCP 443 Internet egress rules from `waf-app-sg`.
6. Retain outbound TCP 443 to `waf-ssm-endpoint-sg`.
7. Verify SSM Session Manager still works after removing the temporary package-installation egress rules.
8. Remove the `0.0.0.0/0` route pointing to the NAT Gateway from the private route table.
9. Confirm the private route table contains only the VPC local route.
10. Delete the NAT Gateway.
11. Wait until NAT Gateway deletion is complete.
12. Release its Elastic IP after confirming it is no longer associated or needed.
13. Verify that both instances remain manageable through SSM.
14. Verify that Apache continues responding locally.

**Expected final state:**

Private Route Table

| Destination | Target |
|---|---|
| `10.30.0.0/16` | local |

There must be no default Internet route through NAT after this phase.

The SSM interface endpoints remain in place.

Do not delete the SSM endpoints when removing NAT.

## Phase 8 — Create the Application Load Balancer Target Group

Create:

- Target Group: `waf-backend-tg`
- Target type: Instances
- Protocol: HTTP
- Port: 80
- VPC: `waf-lab-vpc`
- Health check path: `/`

Register:

- Backend A
- Backend B

Validation:

- [ ] Both instances are registered.
- [ ] Both targets become Healthy.
- [ ] Health-check protocol and port are correct.
- [ ] Health-check path returns a successful response.

Troubleshoot unhealthy targets before creating the ALB.

## Phase 9 — Create Internet-Facing Application Load Balancer

Create:

- Name: `waf-lab-alb`
- Scheme: Internet-facing
- IP address type: IPv4
- Subnets: Public Subnet A and Public Subnet B
- Security Group: `waf-alb-sg`
- Listener: HTTP TCP 80
- Default action: Forward to `waf-backend-tg`

HTTPS/TLS, ACM certificates, custom DNS, and redirects are outside this lab's scope.

Validation:

- [ ] ALB state is Active.
- [ ] Listener exists on HTTP port 80.
- [ ] Correct Target Group is attached.
- [ ] Both targets are Healthy.
- [ ] ALB DNS name responds with HTTP 200.
- [ ] Repeated requests can demonstrate responses from both backend instances.

Do not assume strict alternation between backend responses. ALB routing behavior depends on its configured routing and connection behavior.

## Phase 10 — Create AWS WAF Protection Pack

Use the current AWS WAF console interface.

The newer console may use the terminology **Create protection pack (web ACL)**.

Create:

| Setting | Value |
|---|---|
| Name | `waf-networking-lab-protection` |
| Scope | Regional |
| Region | `ap-south-1` |
| Resource association | `waf-lab-alb` |
| Default action | Allow |

Confirm that the Protection Pack is associated with the correct ALB.

Do not create a CloudFront-scoped WAF configuration.

## Phase 11 — Create the IP Set and Custom Block Rule

Create a regional IPv4 IP Set.

Name:

`waf-lab-ip-set`

Add the user's current public IPv4 address in `/32` format.

Example format:

```text
203.0.113.10/32
```

The example address is illustrative only. Never use it as the actual test IP.

Check the user's public IP immediately before configuration.

Create a custom IP Set rule:

- Match source IP against `waf-lab-ip-set`.
- Action: Block.
- Configure a unique rule priority.

Validation:

- Confirm the IP Set belongs to the correct region.
- Confirm the rule references the correct IP Set.
- Confirm the rule priority is correct.
- Confirm default action remains Allow.

Keep a recovery method available in case the test IP is incorrect or changes.

## Phase 12 — Add AWS Managed Core Rule Set

Add AWS Managed Rules Core Rule Set (CRS).

Configuration:

- Managed rule group: Core Rule Set.
- Initial action override: Count mode.
- No Known Bad Inputs rule group.
- No rate-based rule.
- No CAPTCHA rule.

Do not switch CRS to Block mode in this lab unless the user explicitly approves a change.

Validate the currently available managed rule group and its configuration in the AWS console and official documentation.

## Phase 13 — WAF Metrics and Sampled Requests

For the initial lab:

- Use CloudWatch metrics.
- Use WAF sampled requests.
- Do not enable full WAF logging initially.

Inspect:

- Allowed requests.
- Blocked requests.
- CRS Count matches.
- Sampled request details.

Understand the distinction between CloudWatch metrics, sampled requests, and full request logging.

## Phase 14 — End-to-End Testing

Perform tests in this order.

### Test 1 — Backend Management

Expected:

- SSM connects to Backend A.
- SSM connects to Backend B.
- No public SSH access is required.

### Test 2 — Apache Service

Expected:

- Apache runs on both instances.
- Local HTTP requests return the correct backend response.

### Test 3 — Target Group Health

Expected:

- Backend A is Healthy.
- Backend B is Healthy.

### Test 4 — Baseline ALB Access

Expected:

- ALB returns HTTP 200.
- Backend response content is visible.

### Test 5 — Backend Distribution

Send repeated requests to the ALB.

Expected:

- Responses demonstrate that both backend instances can serve traffic.
- Do not expect guaranteed strict alternation.

### Test 6 — WAF Association

Expected:

- Protection Pack is associated with the correct ALB.
- The intended rules are enabled.

### Test 7 — IP Blocking

With the user's current public IP included in the IP Set:

Expected:

- Request to ALB is blocked.
- Client receives an HTTP 403 response, subject to the configured WAF response behavior.
- WAF metrics and sampled requests show the block.

### Test 8 — Restore Access

Remove the test IP from the IP Set or otherwise deactivate the test block rule.

Expected:

- ALB access is restored.
- Request returns HTTP 200.

### Test 9 — CRS Count Mode

Use a harmless test request that matches a verified current CRS rule.

Expected:

- CRS records a Count match.
- The request is not blocked by that Count action alone.
- Sampled request and metrics provide evidence of the match.

Do not assume arbitrary test strings or URLs will match a managed rule. Verify the relevant current CRS rule before selecting a test request.

### Test 10 — Final WAF Metrics

Inspect:

- Allowed requests.
- Blocked requests.
- Count matches.
- Sampled requests.
- Protection Pack association.

Record the test results and screenshots.

---

## 6. Troubleshooting Checklist

Do not proceed to the next phase until the current issue is resolved.

| Problem | First checks |
|---|---|
| SSM instance offline | IAM role, SSM Agent, endpoint SG, endpoint DNS, endpoint connectivity |
| Apache installation fails | NAT status, private route, public route, DNS resolution, package repository connectivity |
| Apache service fails | Package installation, service status, Apache logs |
| Target unhealthy | Backend Apache status, health-check path, ALB-to-backend SG rules |
| ALB inaccessible | ALB state, public subnet routing, IGW, listener, ALB SG |
| Backend timeout | Backend SG inbound rule, Apache listener, Target Group registration |
| WAF block test fails | Client public IP, IP Set CIDR, WAF scope, region, rule priority, ALB association |
| WAF CRS Count not visible | Test request, managed rule match, sampled request availability, metrics |
| SSM fails after NAT removal | SSM endpoints, endpoint SG, IAM role, DNS, SSM Agent |

When troubleshooting, identify the root cause instead of randomly changing multiple configurations.

---

## 7. Screenshot and Documentation Plan

Repository:

`https://github.com/Aniruddhakharve/aws-vpc-networking-basics`

Proposed files:

```text
architecture/
    AWS-WAF-and-Shield-Architecture.png

docs/
    17-aws-waf-and-shield.md

screenshots/
    [numbered screenshots for each implementation phase]
```

Before assigning screenshot numbers, inspect the current repository screenshot directory to avoid duplicate numbering or overwriting existing screenshots.

Capture relevant screenshots after successful verification, not before.

Suggested evidence:

- VPC details.
- Subnet configuration.
- Route tables.
- Internet Gateway.
- Temporary NAT Gateway.
- SSM endpoints.
- Backend EC2 instances.
- Apache responses.
- NAT removal and final private route table.
- Healthy Target Group.
- ALB listener and DNS response.
- Security Group chaining.
- WAF Protection Pack.
- IP Set and block rule.
- IP blocking test.
- Restored ALB access.
- CRS Count mode.
- WAF metrics and sampled requests.

The final documentation should include:

1. Overview.
2. Architecture.
3. Lab environment.
4. Prerequisites.
5. Step-by-step implementation.
6. Validation.
7. Troubleshooting.
8. Cleanup.
9. Interview questions.
10. How to explain this lab in an interview.
11. Final results.

---

## 8. Cleanup Plan

After completing all tests, clean up resources in a controlled order.

Review dependencies before deletion.

Suggested cleanup:

1. Disassociate or delete the WAF Protection Pack after recording results.
2. Delete the ALB.
3. Delete the Target Group.
4. Delete backend EC2 instances.
5. Delete the SSM interface endpoints.
6. Delete endpoint Security Groups after confirming they are no longer referenced.
7. Delete the backend and ALB Security Groups after dependencies are removed.
8. Delete the EC2 IAM instance profile and role if created solely for this lab.
9. Confirm the NAT Gateway is already deleted.
10. Confirm the NAT Elastic IP has been released.
11. Delete route tables that are no longer required, after removing subnet associations.
12. Delete the Internet Gateway after detaching it.
13. Delete the four subnets.
14. Delete the VPC.

Verify that no billable resources remain.

Check AWS Cost Explorer or the relevant billing dashboard after cleanup. Some charges may appear with a delay.

---

## 9. Important AWS Cost Considerations

Resources that may incur charges include:

- NAT Gateway hourly and data-processing charges.
- Elastic IP charges where applicable.
- SSM Interface VPC Endpoint hourly and data-processing charges.
- EC2 instances.
- Application Load Balancer.
- EBS volumes.
- WAF Web ACL and rule charges.
- CloudWatch metrics and other monitoring charges where applicable.

Before creating each billable resource:

- Check current Mumbai region pricing.
- Explain expected charges.
- Identify temporary and permanent resources.
- Obtain user approval where required.

The NAT Gateway is temporary and must be deleted after Apache installation and verification.

SSM interface endpoints remain until the final cleanup phase.

---

## 10. Implementation Progress Tracker

| Phase | Description | Status |
|---|---|---|
| 0 | Architecture and sandbox validation | Pending |
| 1 | Create VPC | Pending |
| 2 | Create four subnets | Pending |
| 3 | Internet Gateway and public routing | Pending |
| 4 | Temporary NAT Gateway and private routing | Pending |
| 5 | IAM role and SSM endpoints | Pending |
| 6 | Two private backend EC2 instances | Pending |
| 7 | Install Apache and remove NAT Gateway | Pending |
| 8 | Create Target Group | Pending |
| 9 | Create Application Load Balancer | Pending |
| 10 | Create WAF Protection Pack | Pending |
| 11 | Create IP Set and custom block rule | Pending |
| 12 | Add Core Rule Set in Count mode | Pending |
| 13 | Metrics and sampled requests | Pending |
| 14 | End-to-end testing | Pending |
| 15 | Final cleanup | Pending |
| 16 | GitHub documentation and evidence | Pending |

Update this tracker only after the relevant phase has been verified.

---

## 11. Rules for Continuing This Lab in Future Chat Sessions

This document is the master source of truth for the lab.

Whenever continuing the project:

1. Read this runbook from the GitHub repository.
2. Inspect the current progress and completed steps.
3. Identify the last successfully verified phase.
4. Review any user-provided screenshots, errors, or configuration changes.
5. Confirm whether the approved architecture has changed.
6. Continue from the next incomplete step.
7. Do not repeat completed steps unnecessarily.
8. Do not skip validation checkpoints.
9. Do not assume that the GitHub tracker reflects actual AWS state without verification.
10. If information is missing or contradictory, stop and ask before making assumptions.

### Approved Design Decisions

| Decision | Approved Configuration |
|---|---|
| AWS Region | Mumbai (`ap-south-1`) |
| VPC | One VPC |
| Availability Zones | Two |
| Public Subnets | Two |
| Private Subnets | Two |
| Backend Instances | Two |
| Backend Management | SSM Session Manager |
| SSH | Not required |
| Apache Installation | Temporary NAT Gateway |
| NAT Removal | Mandatory immediately after Apache installation and verification |
| ALB | Internet-facing, HTTP port 80 |
| WAF | Regional Protection Pack associated with ALB |
| Custom Rule | IP Set block rule |
| Managed Rules | Core Rule Set only |
| CRS Action | Count |
| Rate-based Rule | Excluded |
| CAPTCHA | Excluded |
| Full WAF Logging | Initially disabled |
| Monitoring | CloudWatch metrics and sampled requests |
| HTTPS/TLS | Outside lab scope |

### Runbook Lifecycle

This runbook is a temporary implementation guide.

Keep it in the repository throughout planning, deployment, validation, troubleshooting, and cleanup.

After:

1. The lab is fully completed.
2. Final lab documentation is committed.
3. Screenshots and evidence are saved.
4. All AWS resources are cleaned up.
5. The user confirms completion.

Delete this runbook from the repository.

Do not delete it before these conditions are met.

**Final instruction:** Follow the approved design unless the user explicitly requests a change. Verify current AWS service behavior rather than relying on memory. Never fabricate test results, resource states, or successful deployment claims.
