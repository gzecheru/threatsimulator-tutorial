---
title: Introduction
content_type: tutorial
weight: 5
menu:
  main:
    title: "Get Started"
    weight: 10
    post: >
      <p>Ready to get your hands dirty? Build a simple Kubernetes cluster that runs a sample app.</p>
card:
  name: tutorials
  weight: 10
---

<!-- overview -->

This hands-on tutorial will provide you the foundation to deploy Threat Simulator environments and run successful proof-of-concepts in live networks. Starting with the deployment of simulated software agents to a live network, you will execute a variety of security assessments in an AWS-hosted sandbox. 

## Lab Objectives

* Agent deployment and troubleshooting
* How to identify and reduce security exposures on IDS/IPS security controls
* How to conduct advanced threat modeling using kill chain scenarios
* How to identify and reduce security exposures on Web Application Firewalls (WAF)
* How to identify and reduce security risk due to data exfiltration attempts
* Maximizing assessment value with SIEM and Endpoint third-party integrations
* Validating the efficacy of Endpoint security controls while mapping TTPs to ATT&CK

<!-- lessoncontent -->

## Training Lab Configuration

For this lab, you will have access to an AWS sandbox that includes a Palo Alto Networks Next-Gen Firewall (NGFW), AWS Web Application Firewall (WAF), and a Endpoint Security control. The selected devices will allow you to exercise different security controls including IDS/IPS, network-based malware, data exfiltration protection, URL filtering, web-application firewall, and Endpoint TTPs.

The lab leverages AWS’s Virtual Private Cloud (VPC) service to enable each student to have access to a clone of the environment depicted below. All private IP addresses shown in the diagram will be the same for all students. However, each sandbox leverages 3 public IPs (**EIP-1**, **EIP-2**, and **EIP-3**) that will be unique to each student and it will be responsbility of each student to make a note of each of these IP addresses to access the various systems.

![AWS Topology](/images/aws-topology.png)

| Interface | Scope | Zone | Private IP | Public IP | AWS Security Group |
|:---------:|:-----:|:----:|:----------:|:---------:|:------------------:|
|   MGMT   |   Firewall management   |   10.0.0.99/24   | EIP-1 | Management traffic |
|   E1/1   |   Data plane, WAN       |   10.0.0.100/24  | EIP-1 | Open |
|   E1/2   |   Data plane, DMZ       |   10.0.1.11/24   | EIP-2 | Open |
|   E1/3   |   Data plane, Branch    |   10.0.2.11/24   | EIP-2 | Open |

All NGFW interfaces are configured to retrieve their IP address using DHCP, but the underlying AWS infrastructure was configured to always provide a static IP address. The following NGFW configuration describes three data plane configurations and their associated IPv4 addresess in the corresponding comment column.

![AWS Topology](/images/welcome-pan-1.png)

![AWS Topology](/images/welcome-pan-2.png)

Each sandbox includes 3 Threat Simulator agents that are pre-deployed, and the 4th agent that will be deployed as part of the first lab session.

| Agent | State | Zone | Private IP | Public IP |
|:---------:|:-----:|:----:|:----------:|:---------:|:------------------:|
|   DMZ        |   Pre-deployed  |   DMZ-Web   | 10.0.1.101/24 | NAT <> EIP-2 |
|   BRANCH-1   |   Pre-deployed  |   Branch    | 10.0.2.101/24 | NAT <> EIP-2 |
|   BRANCH-2   |   NOT Deployed  |   Branch    | 10.0.2.102/24 | NAT <> EIP-2 |
|   BRANCH-3   |   NOT Deployed  |   Branch    | 10.0.2.103/24 | NAT <> EIP-2 |
|   BRANCH-4   |   NOT Deployed  |   Branch    | 10.0.2.104/24 | NAT <> EIP-2 |
|   WAF-1      |   Pre-deployed  |   AWS-WAF   | 10.0.0.201/24 | Behind AWS ALB <> VIP EIP-3 FQDN |

{{< note >}}
**BRANCH-2**, **BRANCH-3**, and **BRANCH-5** agents must be deployed and installed by each student as part of the first lab (Lab 1) and last lab (Lab 7).
{{< /note >}}

| Agent | Type | 
|:-----:|:-----:|
| BRANCH-1 | Linux (Network and Email only-gent) |
| BRANCH-2 | Linux (Network and Email only-gent) |
| BRANCH-3 | Windows 10 (Network, Email, and Endpoint) |
| BRANCH-4 | Windows 10 (Network, Email, and Endpoint) |

## Required Logins

To access the Threat Simulator portal, please use a Google Chrome browser to navigate to https://threatsimulator.cloud
The login credentials will be provided to you by your instructor.

## Accessing Devices and Virtual Machines

To access the devices and virtual machines in your sandbox, you will need to:
1. Provide IPv4 address or CIDR to your instructor for access enablement.
2. Identify the unique access information to your account (sent via email).
3. Download the SSH access keys to access the virtual machines in the AWS sandbox.

{{< note >}}
For the training exercises, contact your instructor for access to the tslab.pem file.
{{< /note >}}

  The SSH key is provided in two formats (PEM for using it with the built in SSH client on Windows 10, MacOS, and Linux) or as a PPK file for Windows users that prefer the PuTTY SSH client:
   * Download **tslab.pem** file (for Mac, Linux users and Windows users that use the native built-in SSH client here. 
   * Download **tslab.ppk** file (for Windows users that use clients such as PuTTY here.
   * For MacOS and Linux users – please change the mode of the key file to 400 after downloading the file. Use the following command in your Mac / Linux terminal
      ```shell
      chmod 400 tslab.pem
      ```
      Alternatively (with sudo):
      ```shell
      sudo chmod 400 tslab.pem
      ```
      {{<note>}}
      For Microsoft Windows users: **tslab.pem** - Please set the key file properties accordingly:
      Right click on the file to access the **Properties**, navigate to **Security** tab, and make sure only you have access and everyone else is removed.
      {{</note>}}

## External links
   * [How to access an AWS VM instance using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)
   * [How to access an AWS VM instance using MacOS/Linux terminal](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
   * [How to install and use the Win10 built-in SSH client](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/WSL.html)

## Access details

| #	| Virtual Machine / AWS Instance |	Access |
|:-:|:------:|:----:|:--------------:|:---------:|
| 1	| VM: NGFW	              | Web UI: https://eip1 ssh -i tslab.pem admin@EIP1 |
| 2	| VM: Splunk              | Web UI: http://eip3:8000 ssh -i tslab.pem admin@EIP1|
| 3	| VM: DMZ-1               | ssh "tslab.pem" ec2-user@eip2:221 |
| 4	| VM: BRANCH-1            | ssh "tslab.pem" ec2-user@eip2:222 |
| 5	| VM: BRANCH-2            | ssh "tslab.pem" ec2-user@eip2:223 |
| 6	| VM: BRANCH-3            | RDP to eip2:301 |
| 7	| VM: BRANCH-4            | RDP to eip2:302 |
| 8	| VM: WAF-1               | ssh "tslab.pem" ec2-user@eip4 |
| 9	| Threat Simulator Portal | https://threatsimulator.cloud |

## {{% heading "whatsnext" %}}
* Lab-1 [Agent Deployment](/docs/tutorials/agent-deployment/).

