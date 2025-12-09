---
title: "Lab2: Web Browser exploits"
linkTitle: "Lab2: Web Browser exploits"
weight: 100
description: >-
     Lab: Web Browser exploits |
---

## What you will learn

In this lab you will run several scenarios that will validate the protection of the *Branch* security zone protected by the Palo Alto Networks NGFW. This zone includes two agents: BranchAgent1 (pre-redeployed) and BranchAgent2 (installed in Agent Deployment lab).

* Understand how to run security instrumentation to validate IDS/IPS against client-side exploits
* Understand how to leverage agent groups to run assessments using multiple locations simultaneously
* Understand how security policies can impact the security outcome
* Understand how security protection and detection is reported

## Overview

A typical medium or large Enterprise has multiple offices spread out around the country or the globe. Those branch offices require access to corporate data and services as well as protection from emerging threats. 

Branch office network security represents the means to secure internet traffic between branch offices and other branch offices, data centers, headquarters or remote employees. Keeping data in transit secure and ensuring proper access control are critical to protecting an organization.

### What is an Intrusion Prevention System?

An Intrusion Prevention System (IPS) is a network security/threat prevention technology that examines network traffic flows to detect and prevent vulnerability exploits. Vulnerability exploits usually come in the form of malicious inputs to a target application or service that attackers use to interrupt and gain control of an application or machine. Following a successful exploit, the attacker can disable the target application (resulting in a denial of service) or can potentially gain access to all the rights and permissions available to the compromised application.

###### (Source: https://www.paloaltonetworks.com/cyberpedia/what-is-an-intrusion-prevention-system-ips)

### Prevention

The IPS often sits directly behind the firewall and provides a complementary layer of analysis that negatively selects for dangerous content. Unlike its predecessor the Intrusion Detection System (IDS)—which is a passive system that scans traffic and reports back on threats—the IPS is placed inline (in the direct communication path between source and destination), actively analyzing and taking automated actions on all traffic flows that enter the network. Specifically, these actions include:

* Sending an alarm to the administrator (as would be seen in an IDS)
* Dropping the malicious packets
* Blocking traffic from the source address
* Resetting the connection

As an inline security component, the IPS must work efficiently to avoid degrading network performance. It must also work fast because exploits can happen in near real-time. The IPS must also detect and respond accurately, to eliminate threats and false positives (legitimate packets misread as threats).

![IPS](/images/Ips_dg.png "Test Bed")

### Detection

The IPS has a number of detection methods for finding exploits, but signature-based detection and statistical anomaly-based detection are the two dominant mechanisms.

Signature-based detection is based on a dictionary of uniquely identifiable patterns (or signatures) in the code of each exploit. As an exploit is discovered, its signature is recorded and stored in a continuously growing dictionary of signatures.

Signature detection for IPS breaks down into two types:

1. Exploit-facing signatures identify individual exploits by triggering on the unique patterns of an exploit attempt. The IPS can identify specific exploits by finding a match with an exploit-facing signature in the traffic stream
2. Vulnerability-facing signatures are broader signatures that target the underlying vulnerability in the system that is being targeted. These signatures allow networks to be protected from variants of an exploit that may not have been directly observed in the wild, but also raise the risk of false positives.

**Statistical anomaly detection** takes samples of network traffic at random and compares them to a pre-calculated baseline performance level. When the sample of network traffic activity is outside the parameters of baseline performance, the IPS takes action to handle the situation.

**Intrusion Prevention and Detection** is a security measure that is commonly implemented as a standalone device or it is bundled with other security measures in UTM (unified threat management) and NGFW (next generation firewall) devices. IDS/IPS security measures can be used as an additional network security layer to protect corporate users and datacenter servers and applications. It monitors and protects outbound and inbound connections, as well as east-west traffic (lateral movement).

**Threat Simulator** provides a set of security assessments that help validate protection of IDS/IPS deployments for both LAN perimeter (branch, campus, corporate networks), Datacenter edge and Datacenter Core.

This lab will explore security assessments that focus on exploiting client-side applications, focusing on protection assessments that are representative to a branch office location. Other labs in the course will focus on assessing protection of web applications and lateral threat movement.

**Web browser vulnerabilities and File Format Vulnerabilities** are two popular methods to exploit client-side applications running on user’s workstations in a branch office. Threat Simulator provides security assessments covering both type of exploits. 

## Topology

In this section of the lab you will interact with the following elements:

1.	Threat Simulator agents deployed to the Branch security zone:
     ```shell
     10.0.1.101 	BranchAgent1 -> ssh -i tslab.pem ec2-user@EIP-2:222	
     10.0.2.101 	BranchAgent2 -> ssh -i tslab.pem ec2-user@EIP-2:223
     ```

2.	The Splunk SIEM and Threat Simulator SIEM agent:
    ```shell
    10.0.0.50 	Splunk VM 	; Web portal access via http://EIP-3:8000(admin/<password>)
     ```
{{<note>}}
Splunk is currently enabled on http and NOT https. You may have to force that in your browser.
{{</note >}}

3. The Paloalto next generation firewall:
     ```shell
     10.0.0.99  Management Interface behind EIP1	https://EIP-1 (admin /<password>)
     10.0.0.100 WAN / external zone			
     10.0.1.11	DMZ Security Zone
     10.0.2.11	Branch Security Zone
     ```
![Topology](/images/test-bed.png "Test Bed")

## Validate SIEM agent

To ensure that the SIEM corelation is operational, using your Threat Simulator web user interface, navigate to the **Settings > SIEM page** and review the configuration so that your SIEM agent is functional and can log events.

1. Confirm the SIEM agent is up and running – click refresh if the Agent shows as being down.
![SIEM agent](/images/siem-agent.png "SIEM agent")

2. Review the SIEM configuration settings: 

     ```shell
     SIEM Type = Splunk
     Syslog Setup
     Server = 10.0.0.50
     Protocol = Syslog Protocol (RFC 5424)
     Transport = TCP
     Port = 5514
     Facility = LOG_USER(1)
     SIEM Setup
     Server = 10.0.0.50
     Management = 8089
     Username = admin
     Password = <password>
     ```
     ![SIEM setup](/images/siem-setup.png "SIEM setup")

3. Select the Test button to validate the agent can communicate with the Syslog Server and Splunk SIEM. Watch the console output and confirm Configuration Check: Complete message is displayed (first line)

     ![Config Check](/images/config-check.png "Config Check")

## Exercise 1: Validating IPS controls against web-browser exploits

This exercise will intentionaly run with the IDS/IPS security control disabled. The Palo Alto NGFW security policy was already preconfigured for you to use with no security protection. The relevant security policy on the firewall can be found under Policies > Security and is shown as rule 10 OUTBOUND – Allow All that is applied to traffic originating from branch and dmz-web security zones to any destination IP address in the external zone (public internet). 

Confirm that your security policy shows **Profile = None** (no security inspection was configured) for rule 10:

![Profile Security Policy](/images/profile-sec.png "PAN NGFW security policy for exercise 1")

Finally confirm your SSL DPI inspection is enabled on Paloalto NGFW – see Policies > Decryption. Make sure both rules are enabled: **DPI_SSL_EXCEPTIONS** and **DPI_SSL_BRANCH_OUTBOUND** are enabled.

If, not select the profiles and click on the Enable button at the bottom of the page and Commit:

![SSL DPI inspection is enabled](/images/ssl-dpi.png "SSL DPI inspection enabled")

For this exercise you will use the **Demo - Web Browser assessment (6 audits)**. The assessment includes a small subset of the audits found in the Web browser vulnerabilities assessment.

![Web Browser Demo assessment](/images/web-demo.png "Web Browser Demo assessment")

### Steps:
1. Using Google Chrome browser navigate to https://threatsimulator.cloud and authenticate using your assigned credentials. 
2. Use the **Agent**->**Topology** viewer to confirm your agents are online.
3. Navigate to the **Assessments**->**Assessments View** screen, then locate the Demo security assessment parent. Tip: Type **Demo** in the page search bar then select enter key to apply the filter. The assessment should have at least 3 sub-assessments.
4. Click on the Demo parent assessment to expand its content and view the child-assessments. Then click on the Demo – Web Browser assessment to expand the details of the assessment you will run.
     
     ![Web Browser Demo assessment](/images/demo-det.png "Web Browser Demo assessment")

5. Click the "Assessment details" icon quick action on the right side of the Demo – Web Browser assessment name to view the individual audits included in the assessment:

     ![Web Browser Demo Assessment Details Icon](/images/dwbassessmentdetail.png "Web Browser Demo assessment")
     
     ![Web Browser Demo assessment](/images/web_browser_exploits_10.PNG)

6. Review the audits then close the window:

7. Click the copy icon quick action on the right side of the Demo – Web Browser assessment to create a scenario to run this assessment. This opens the Create a Scenario screen and sets the values in the first step to Instrumentation and Demo – Web Browser

     ![Web Browser Demo assessment](/images/web_browser_exploits_11.png)

8. In the Create a Scenario screen, for the second step of the wizard select AgentBranch1 

9. Give your scenario a name by typing: **Branch Web Browser Protection**

10. Start the test execution by selecting + Create and Run Scenario. 

You will be directed to the Dashboard > Scenario Results. 

11. Wait 2 minutes until the test completes, then review the results. 
     The key measurements are shown in the screenshot below (Dashboard > Scenario Results > Ex1: Branch Protection Web Browser)
     ![Web Browser Demo assessment](/images/web_browser_exploits_12.png)

### Takeaways

Threat Simulator identified that none of the browser exploits have been prevented on the validated between Dark Cloud and BranchAgent1:

| Scenario | Prevention Score | Detection Score | Total Audits | Passed | Failed | Exceptions |
| :-------:| :---------------:|:---------------:|:------------:|:------:|:------:|:----------:|
| Ex1: Branch Protection Web Browser | 0% | 0% | 6 | 0 | 6 | 0 |

12. Select the Details button (see highlighted area on the right side of the screen in the above screenshot) to display the per audit results and you may have to toggle the History arrow to toggle the historical bar graphs:

     ![Web Browser Demo assessment](/images/web_browser_exploits_13.png)

13. Click on one audit name to expand and obtain details.

{{<note>}}
Make a note of the IPv4 address of the Dark Cloud agent (3.140.84.37 in the screenshot) and use it to compare it with logs on Palo Alto NGFW.
{{</note >}}

14. Close the Detailed Results window and confirm Palo Alto NGFW did not block or deny any traffic from BranchAgent1 (10.0.2.101) and no Threat logs are reported. On Palo Alto Networks refer to: Monitor > Threat page to confirm no threat events are reported and on Monitor > Traffic to see the connections.

     ![Web Browser Demo assessment](/images/web_browser_exploits_14.png)

     ![Web Browser Demo assessment](/images/web_browser_exploits_15.png)

     ![Web Browser Demo assessment](/images/web_browser_exploits_16.png)

### Takeaways

* With the current PAN NGFW policy, none of the web browser exploits (audits) have been detected or prevented. This is aligned with our expectation as we’ve applied no security inspection on the path
* Threat Simulator results and PAN NGFW Traffic and Threat log confirms our results
* The Traffic logs shows outbound SSL traffic with two IPs (one used by the agent in the Dark Cloud and the second one used by the agent to communicate with our SaaS backend)

## Exercise 2: Validating IPS controls with default policies

In this exercise, you will repeat the test after changing Palo Alto NGFW’s security policy to use the default vulnerability protection for the outbound communication of the agents in the Branch security zone.

### Steps:
1. On the NGFW, navigate to Policy > Security 
2. Locate rule 10 named Allow all outbound traffic and click on the name to open the Security Policy Rule
3. Select the Actions page and change the Vulnerability Protection from None to Default. 
4. Select OK to close the Security Policy. 

     ![Web Browser Demo assessment](/images/web_browser_exploits_17.png)

5. Select Commit to apply the Security Policy as running configuration on PAN NGFW.
6. (Optional) - Delete all your traffic and threat logs from PAN NGFW before you run a new scenario so that you can quickly understand all network events and threat events created during your scenario
{{<note>}}
TIP: Scroll down to the bottom of the *Device > Logs Settings* page then click the *Clear Traffic Logs* and *Clear Threat*, *URL and Data Logs* links.
{{</note>}}
7. Re-run the scenario and observe the new outcome: go back to *Threat Simulator -> Scenario Results* and click on the “Run” icon:

     ![Web Browser Demo assessment](/images/web_browser_exploits_18.png)

8. Review the scenario results – wait approximately 60 more seconds for the detection score to be updated. The correlation of the SIEM events received from PAN NGFW is conducted only after all audits in the assessment are executed:

     ![Web Browser Demo assessment](/images/web_browser_exploits_19.png)

{{< note >}}
Your setup was preconfigured to use SPLUNK (you can see the SIEM settings by navigating using Threat Simulator web user interface > Settings > SIEM). An instructor lead demonstration will cover the SIEM integration at the end of the class.
{{< /note >}}

### Takeaways

Threat Simulator identified that some of the browser exploits have been prevented on the validated between Dark Cloud and BranchAgent1.

| Scenario                          | Prevention Score       | Detection Score | Total Audits | Passed | Failed | Exceptions |
| :--------------------------------:| :---------------------:|:---------------:|:------------:|:------:|:------:|:----------:|
| Ex: Branch Protection Web Browser | 67%                    | 83%             | 6            | 4      | 2      | 0 |

9. Review the detailed results by selecting on Details button:
* Review and observe the list of audits that failed vs pass
* Browse the information provided by Threat Simulator in different pages
* For audits with Detection = PASS, review the SIEM events page logged by Threat Simulator and pulled from the Splunk SIEM
* Review the events on the Splunk SIEM (http://EIP3:8000 – replace EIP3 with the IP of your Splunk) 
* Review the remediations and compare them with your security policy

Detailed scenario results page shows that prevention failed for 2 audits and passed for 4, while detection failed for 1 and passed for 5 audits.

![Web Browser Demo assessment](/images/web_browser_exploits_20.png)

**Can you tell why?** What actions did PAN NGFW report under Monitor > Threat ? Can you tell how many attacks PAN NGFW detected and how many have been prevented by checking the firewall logs?

![Web Browser Demo assessment](/images/web_browser_exploits_21.png)

Click on the last audit “Google Chrome V8 AwaitedPromise Update Bug” to expand all the details then pay attention to the highlighted areas. Review and analyze the data under the SIEM tab:

![Web Browser Demo assessment](/images/web_browser_exploits_22.png)

Now compare it with the second audit Chrome browser FileReader API use after free that was both prevented and detected. Did you notice the Action = blocked is reported on the last SIEM event reported from PAN while the previous audit analyzed had Action = Allowed? Can you tell why?

![Web Browser Demo assessment](/images/web_browser_exploits_23.png)

Did you notice the historical results? Note the History section highlighted below. It can be collapsed or expanded (click on History to try to collapse/expand)

{{<note>}}
Tip: You can click on each bar to see the associated results with that run. The red and green colors show the volume of audits that have failed vs. passed the prevention checks. We can see an improvement in the prevention score:
{{</note>}}

![Web Browser Demo assessment](/images/web_browser_exploits_24.png)

### Remediations

To get the remediations specific to PAN NGFW we first need to configure PAN NGFW on the network path. You can do this from the detailed results page or from the Topology screen by clicking on the network path
* From the detailed results page, select the   to add PAN IPS on the path as a security measure
* Add a new profile by selecting +Create a Security Profile
     ![Web Browser Demo assessment](/images/web_browser_exploits_25.png)

* Give your profile a name (e.g: my-pan-ngfw)
     ![Web Browser Demo assessment](/images/web_browser_exploits_26.png)

* Select +Add Security Control (2) to add Paloalto IPS on the path:
     ![Web Browser Demo assessment](/images/web_browser_exploits_27.png)

* Finally, complete the operation selecting Save & Apply

Now Threat Simulator can provide specific remediations for PAN IPS security control
Proceed back to the detailed scenario results and expand on the details associated with “Google Chrome V8 AwaitedPromise Update Bug, which has the result of Prevention = Fail along with Detection = PASS.

Select the Recommendations tab from the expanded audit detailed results to display remediations.

![Web Browser Demo assessment](/images/web_browser_exploits_28.png)

{{< note >}}
The recommendation provided suggests us to enable the signature [54530] on PAN NGFW
{{< /note >}}

Now let’s check if PAN NGFW default vulnerability protection policy includes this exploit signature: On PAN NGFW, navigate to Objects > Security Profiles > Vulnerability Protection then click on the default vulnerability protection profile:

![Web Browser Demo assessment](/images/web_browser_exploits_29.png)

Select the Exceptions tab, then check the Show all signatures checkbox (bottom left side) and search for signature 54530 as shown in the screenshot. Note the Action for this signature is set to default (alert).

{{< note >}}
Severity = High for this vulnerability
{{< /note >}}

![Web Browser Demo assessment](/images/web_browser_exploits_30.png)

On the Rules tab of the same vulnerability protection profile we can see that client-side vulnerabilities *(Host Type = client) with Severity = High* have the action to implement the default action specified for each signature. However, signature 54530 has default action to alert.

![Web Browser Demo assessment](/images/web_browser_exploits_31.png)

Select Cancel to close this configuration profile, then review the same configuration in the PAN NGFW strict configuration profile. The strict vulnerability protection profile uses action =  reset-both for all signatures for host type = client and severity = high. Hence, changing the policy to strict vulnerability profile should result help us prevent this attack scenario.

![Web Browser Demo assessment](/images/web_browser_exploits_32.png)

### Review SIEM events on Splunk

Using your browser open your Splunk management page using http://<EIP3>:8000 (example: http://15.222.99.103:8000). 

Use admin/<password> if prompted for credentials

Navigate to the search page (e.g for my setup: http://15.222.99.103:8000/en-US/app/search/search)

You can search the events from PAN NGFW and Threat Simulator by applying the following search criteria:
```shell
“index="pan_index"OR index="threatsim_index"
```
  
![Web Browser Demo assessment](/images/web_browser_exploits_33.png)

 ## Exercise 3: Validating IPS controls with strict policies
  
In this exercise, you will re-run our web browser protection validation scenario using a PAN NGFW security policy that uses the strict vulnerability profile.
1. Change the security policy on PAN NGFW for Rule 10 to use strict vulnerability profile: **Policy > Security Policy > click on OUTBOUND – Allow All (Rule 10)**
2. Select Actions page then set the Vulnerability Protection profile to *strict*
     ![Web Browser Demo assessment](/images/web_browser_exploits_34.png)
3. Commit the confiugration in Palo Alto NGFW
4. Re-run your Threat Simulator scenario and compare the results

| Scenario                           | Prevention Score       | Detection Score | Total Audits | Passed | Failed | Exceptions |
| :---------------------------------:| :---------------------:|:---------------:|:------------:|:------:|:------:|:----------:|
| Ex3: Branch Protection Web Browser | 83%                    | 83%             | 6            | 5      | 1      | 0 |

 Can you tell if you can optimize the PAN NGFW policy further to achieve 100% protection?
  
 
## {{% heading "whatsnext" %}}
* Lab-3 [Advanced Threat Modeling](/docs/tutorials/change-me/).
