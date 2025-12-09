---
title: "Lab5: Data-Loss-Prevention"
linkTitle: "Lab5: DLP"
weight: 100
description: >-
     Page description for heading and indexes.
---

## What you will learn

* Introduction to Data Exfiltration.
* How to run a sample DLP scenario.

## Introduction to Data Exfiltration

Exfiltration of stolen data from breached or compromised networks is one of the chief concerns of CISOs and, as a result, there are many security solutions in place designed to prevent such scenarios. SecOps tools, like Threat Simulator, can be continuously utilized by security analysts in order to validate the functionality of security controls that are responsible for preventing unauthorized data exfiltration. As with all network security concerns, new and more sophisticated data exfiltration techniques are continuously being created in order to defeat Data Loss Prevention (DLP) solutions. In this lab, you will perform the role of a Threat Simulator customer performing their routine job in validating a deployed DLP solution against various techniques within the Threat Simulator tool.

Exfiltrated data can take many forms and can be unique to an organization. A ‘point of sale’ enterprise customer may value customer sales credentials above all such as credit card numbers with corresponding expiration dates. A biotech organization may have Intellectual Property (IP) that may be of material worth. A government agency may have detailed employment records that could be a breach of national security should they be successfully exfiltrated. The list goes on.

### Exercise 1: 

This lab will utilize BranchAgent1, which is protected by the Palo Networks Next-Gen Firewall.
Objective: Run the Data Exfiltration assessment to determine if outbound traffic is protected from such scenarios.

Requirements:
* Access to Threat Simulator portal.
* Access to the Palo Alto Networks NGFW.

1. Login to https://threatsimulator.cloud -- if you haven’t done so already, open a tab in your browser and login with the credentials that you have been provided by your instructor.

     1. In the Topology section, ensure that BranchAgent1 is displayed and has at least on path to the Dark Cloud, and also should have internal connections to each other as depicted below:

          ![WAF Lab](/images/lab_dlp_1.png)

2. Create a new scenario:

     1. Navigate to Assessments -> Data Exfiltration and expand all child audits:

          ![WAF Lab](/images/lab_dlp_2.png)

          Select PII Exfiltration via HTTP POST and click on the New Scenario icon:

          ![WAF Lab](/images/lab_dlp_3.png)

3. Assign BranchAgent1 to the newly created scenario and click on the Advanced:

     ![WAF Lab](/images/lab_dlp_4.png)

     1. Select the service port as HTTP and click on Save:

          ![WAF Lab](/images/lab_dlp_5.png)

{{<note>}}
In this scenario, http:80 will be utilized so the PCAPs can be retrieved and analyzed in plaintext. In realistic scenarios, https:443 is recommended since attackers are known to utilize encryption in order perform evasive maneuvers and gain additional protection from security controls.
{{</note>}}

5. Click on Create and Run Scenario:

     As the scenario runs, the GUI will expand into details to display results of each audit in a tabular view that displays the result of each audit in real-time. The end-result will indicate a failure of all audits as demonstrated in the below screen capture:

     ![WAF Lab](/images/lab_dlp_6.png)

     1. Click on Details to view additional information.

6. Click on PCAP icon to view additional information on the failed audits and click on the PCAP icon for the first audit:

     ![WAF Lab](/images/lab_dlp_7.png)

     The details section provides a summary of the prevention results in addition to the specifics of each audit, which includes the format of the exfiltration. Clicking on the PCAP icon next to the to the CSV audit will re-run the audit with additional instrumentation enabled – this allows Threat Simulator to provide a dual-perspective PCAP to the end user: one from the agent and the other from the cloud.

7. Analysis of PCAPs:

     Once the instrumented audit completes, the PCAPs should be available as a download link:

     ![WAF Lab](/images/lab_dlp_8.png)

     1. The PCAP will be available as a capture-agent-run-id-.*.tar file download option. Un-tar this tar file to reveal two files: agent_audit.pcap and dark_agent_audit.pcap.

     2. **OPTIONAL**: Utilizing a tool such as Wireshark for PCAP analysis, open either the agent_audit.pcap or the dark_agent_audit.pcap and find and export the exfiltrated data. Can you determine if the data is being exfiltrated from the command line or the web interface?

8. Remediate:

     1. Open a new browser tab and login to the Palo Alto Networks Next-Gen Firewall.

     2. Access the **Policies > Security > OUTBOUND** – Allow All security policy by clicking on the link:

          ![WAF Lab](/images/lab_dlp_9.png)

     3. Update the Data Filtering section from None to “PII Data Filtering” and then click on OK:

          ![WAF Lab](/images/lab_dlp_10.png)

          Once the changes are made, make sure to Commit (top-right) them:

          ![WAF Lab](/images/lab_commit_icon.png)

          ![WAF Lab](/images/lab_dlp_11.png)

9. Re-run assessment:

     1. Proceed back to Threat Simulator and under the Scenarios section, re-run the Data Exfiltration scenario:

          ![WAF Lab](/images/lab_dlp_12.png)

          Once the scenario completes the re-run, it should indicate at least one successful audit:

          ![WAF Lab](/images/lab_dlp_13.png)

     2. **OPTIONAL**: The PII Data Filtering object that is configured is fundamentally simple. Can you expand on this configuration? You may refer to the Palo Alto Networks guide for more information:

          https://docs.paloaltonetworks.com/pan-os/8-1/pan-os-admin/threat-prevention/set-up-data-filtering

     3. **OPTIONAL**: Can you corelate the event in Palo Alto Networks event logs?


## {{% heading "whatsnext" %}}
* Lab-6 [Email Gateways](/docs/tutorials/lab-email-gateways/).
