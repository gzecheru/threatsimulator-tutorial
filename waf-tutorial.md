---
title: "Lab4: Web Application Firewalls"
linkTitle: "Lab4: Web Application Firewalls"
weight: 100
description: >-
     Identify and reduce exposures on Web Application Firewall (WAF)
---

## What you will learn

* What is a Web Application Firewall (WAF)?
* How to model web application security assessments
* How to validate Datacenter protection against most common web application attacks
* Using Kill chain modeling for validating WAF datacenter protection
* How to identify security exposure on popular security controls like WAF using Monero Killchain and web application security assessment

## WAF Overview

A WAF (Web Application Firewall) is a filter that sits in front of your application inspecting incoming traffic for potential threats and malicious activity. It is one of the most common means of protecting against attacks at the application layer.

Securing your web applications is a necessity because per Verizon DBIR 2019 report, 52% of the data breaches featured hacking with web application as the top action vector. However, in a 2018 Mozilla survey of the top 1 million websites, a staggering 90+% earned an F for failure to implement basic measures that would protect them from common attack methods. Companies dragging their feet to adopt and deploy application security measures to protect against the evolving threat landscape can have damaging ramifications.

Historically, web application firewalls have been deployed as an appliance sitting within an organization’s data center. But an on-premises WAF is only as good as the overall company’s security, because the solution is installed locally. As companies continue to rapidly transition to the cloud and customers are demanding more agility, these WAF appliances are not sufficient in protecting against attacks on the edge of the network, because they reside deep within the network itself.

To address this security gap, enterprises are looking more and more to cloud WAF offerings that have the ability to identify and mitigate malicious traffic. This traffic may attempt to damage, take down or steal sensitive information — such as credentials, or personal data from a cloud-based application or website — before the malicious traffic ever enters the network in the first place. 

Additionally, a cloud WAF is far less complex to deploy and integrate with existing security solutions. Cloud-based WAFs are often managed by a SaaS provider and easily scale. This makes them a more appealing solution for smaller organizations that lack the internal resources to support their own security operations centers (SOCs) but still must meet requirements such as the General Data Protection Regulation. The access to an experienced SOC to offload WAF tuning is imperative as well.

On the market today, AWS WAF service and Azure WAF service are the most widely adopted WAF solutions. Keysight Threat Simulator (TS) can easily and continuously validate and assess the effectiveness of customer deployment of those services.

## Lab Setup

For the AWS ALB & WAFv2 service setup, we will go over it with instructor led walk-through, which includes:
* ALB overview with listener setup
* Target overview with health check setup
* WAFv2 and Web ACL rule setup

Steps:
1. Configure the Threat Simulator TS-WAF-Agent to be placed behind the AWS Load Balancer/WAF

     1. After logging into your TS management portal, first check your Agent page and make sure the TS-WAF-Agent is up and running…

          ![WAF Lab](/images/lab_waf_1.png)

     2. Click TS-WAF-Agent setting icon on the right (diagram below) to add AWS ALB/WAF as the network security control

          ![WAF Lab](/images/lab_waf_2.png)

     3. Configure the Load Balancer settings for the TS-WAF-Agent agent:
          * **FQDN**: this is the AWS ALB’s DNS name (to be provided in the information sheet for the lab student)
          * **Hostname**: waf-agent (this field becomes critical when your WAF protects multiple sites)
          * **Protocol**: HTTPS
          * **Port Override**: 443 (this is the port for target health check)
          * **DO NOT FORGET** to check **ENABLED**
          * Save to complete LB setup

     ![WAF Lab](/images/lab_waf_3.png)

2. Check TS-WAF-Agent services and configure the proper PATH

     1. Go back to Topology page, click TS-WAF-Agent icon and rescan the service(s) 

          ![WAF Lab](/images/lab_waf_4.png)

     2. After the completion of the rescan, please click the path icon (the circle between the network segment between TS-WAF-Agent and DarkCloud) to configure the proper path and check the services available

     3. Please follow the steps as indicated in the diagram below…

          ![WAF Lab](/images/lab_waf_5.png)

     4. Only HTTP and HTTPS services will be shown as the incoming services towards TS-WAF-Agent behind AWS ALB/WAF protection

          ![WAF Lab](/images/lab_waf_6.png)

### WAF Exercise 1: Running the Demo - Web Application Security Assessment

Web Application Security Assessment is the most comprehensive suite so far on the Threat Simulator. It covers all major web application vulnerabilities following OWASP Top 10 list. It validates the network security controls for commonly used enterprise web applications. The Web Application Security Assessment suite includes the following sub-assessments:
* Cross Site Scripting (XSS)
     * Local File Inclusion (LFI)
* Remote File Inclusion (RFI)
* SQL Injection
* OS Command Injection
* Code Injection
* Web Server Vulnerability

In this lab, we will run a small demo set of Web Application Security assessment against our TS-WAF-Agent to check the effectiveness of the AWS WAF protection.

1. Create a scenario using the Demo - Web Application Security assessment and run it.

     ![WAF Lab](/images/lab_waf_7.png)

2. Please follow the steps as indicated in the diagram below to create demo Web Apps Security assessment scenario and run it.

     ![WAF Lab](/images/lab_waf_8.png)

     ![WAF Lab](/images/lab_waf_9.png)

     Based on the initial AWS WAF Web ACL rules set (empty), you will notice that all audits have failed due to insufficient WAF security controls:

     ![WAF Lab](/images/lab_waf_10.png)

3.  Navigating to the recommendation page for the second audit (cPanel 9.10-R85 ignorelist.html account Parameter XSS), which is a cross-site scripting (XSS) attack, will reveal specific recommendations:

     ![WAF Lab](/images/lab_waf_11.png)
 
4. In order to remediate this and provide the required inspection and enforcement, inform your instructor that you are ready to rerun your assessment with the appropriate WAF controls enabled. For this, provide your student # so the appropriate sandbox is enabled with the Amazon WAF rulesets.

The corresponding rules sets required to be enabled include AWSManagedRulesCommonRuleSet and AWSManagedRulesSQLiRuleSet. Refer to AWS WAF ACL Managed Rules for more information.
  
5. Re-run the assessment and make a note of the change.


## {{% heading "whatsnext" %}}
* Lab-5 [Data-Loss Prevention](/docs/tutorials/dlp-lab/).
