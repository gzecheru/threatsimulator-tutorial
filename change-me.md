---
title: "Lab3: Advanced Threat Modeling"
linkTitle: "Lab3: Advanced Threat Modeling"
weight: 100
description: >-
     Page description for heading and indexes.
---

## What you will learn

* What is a kill chain?
* Lockheed kill chain & MITRE’s ATT&CK framework
* Using kill chains to conduct advanced threat modeling
* How to run the Wannacry kill chain

## Industry Frameworks

Originally established by Lockheed Martin as a military model to define the structure of an attack for the purpose of identifying, preparing, engaging, and destroying a target; the cyber Kill Chain was adopted by the information security community to define the phases of a cyberattack:
1. **Reconnaissance**: Intruder identifies a target and its vulnerabilities.
2. **Weaponization**: Intruder creates malicious software targeting a specific vulnerability.
3. **Delivery**: Intruder transmits a weapon towards a target.
4. **Exploitation**: Malware exploits vulnerability to execute malicious code. 
5. **Installation**: Malware installs itself into the operating system.
6. **Command and Control**: Malware allows the intruder with the ability to define instructions.
7. **Actions of objectives**: Intruder takes malicious actions such as lateral movement, data exfiltration, encrypted ransomware, etc.

MITRE’s Adversarial Tactics, Techniques, and Common Knowledge (ATT&CK™) framework is the industry recognized, and so far, the most comprehensive knowledgebase of tactics and techniques used by threat hunters, red teams, blue teams, and purple teams to classify attacks and assess an organization’s risks. This framework also has a list of tactics that define the stages of a cyberattack:
1. **Initial Access**
2. **Execution**
3. **Persistence**
4. **Privilege Escalation**
5. **Defense Evasion**
6. **Credential Access**
7. **Discovery**
8. **Lateral Movement**
9. **Collection**
10. **Exfiltration**
11. **Command and Control**

To compare the two models, the Lockheed Kill Chain offers a higher-level view of how the attack is carried out with an emphasis on perimeter security whereas the ATT&CK™ version provides emphasis around the post-compromise aspects of a cyberattack such as the patterns and techniques that attackers use to gain access to networks, perform lateral movement, remain undetected, and carry out malicious actions.

The WannaCry Kill Chain Threat Simulator assessment follows the Kill Chain model, however and where applicable, the MITRE ATT&CK™ techniques are referenced accordingly. The internal variation of this assessment, WannaCry – Internal Source, follows the techniques that are applicable and associated with MITRE ATT&CK™’s documented techniques. The below Exercise 1 focuses on the former whilst exercise 2 focuses on the latter.

## Kill Chains and Advanced Threat Modeling

Threat modeling in the context of cybersecurity is a logical and systematic way to connect procedures, tactics, and techniques to proactively determine cybersecurity risks in each environment. By utilizing proven methodologies, red or blue team members typically incorporate threat modeling into their workflows while defining target systems, roles (typically red for offensive and blue for defensive), and expected outcomes.

With Keysight’s Threat Simulator, security teams can model Kill Chains by running them as assessments on specific targets especially areas within networks known as DMZ or Demilitarized Zones – these are typically segments or subnets that contain a host of services that are directly exposed to untrusted networks such as the Internet. The below diagram illustrates one such example:

![Threat Modeling](/images/lab3_threat_modeling_1.png)

In order for the web server to effectively serve pages on known ports such as 80 (HTTP) and 443 (HTTP/over-SSL) and also access internal data elements such as a database on an internal host, the perimeter firewall will be required to open ports 80, 443 and also allow the web server to access internal databases through known SQL ports such as 1433. 

If the perimeter firewall is configured correctly, the firewall should only allow ingress access to TCP ports 80 and 443 and deny all other ports. However, if there’s a misconfiguration such as allowing additional or all ports to the web server then the attack surface increases significantly. One way to assess such a situation is to run a Kill Chain assessment.

The internal firewall should prevent lateral movement from in and out of the trusted internal zones. 

### WannaCry
In May 2017, WannaCry Ransomware APT created headlines around the world by exploiting a zero-day vulnerability on Microsoft Windows systems, particularly Microsoft Windows servers that were misconfigured to be open on TCP port 445, which is a designated port for SMB file sharing, printer device sharing, and access to remote services. 

Remote access to this port on an unpatched Microsoft Windows system provides a window of opportunity for attackers to utilize a buffer overflow exploit technique known as ETERNALBLUE to gain escalated privileges and perform lateral movement.

Remote exploitation is not the only attack vector for a WannaCry infection and there are other known vectors. These include downloads from malicious Websites and internal brute-forcing Remote Desktop Protocol (RDP) credentials from internally effected hosts, etc.

Although WannaCry infections today are rare they still do occur due to a combination of misconfiguration and unpatched Microsoft Operating systems, which only increases the need for security operational engineers to perform continuous assessments to minimize the risk of a potential breach. The lab below outlines a use case in which a red or blue SecOps team members can utilize to assess the risk of a WannaCry infection in their respective DMZ zones.

### Lab Setup – WannaCry Killchain Lab
This lab will use the DMZ WebAgent and BranchAgent1 agents that are protected by PAN NGFW:

![Threat Modeling](/images/lab3_threat_modeling_2.png)

![Threat Modeling](/images/lab3_threat_modeling_3.png)

Figure: WannaCry Scenario Logical Topology (Internal 1 = DMZ WebAgent, Internal 2 = BranchAgent1)

## Exercise 1: WannaCry Killchain Lab (DMZ)

This lab will use the DMZ WebAgent and BranchAgent1 agents that are protected by PAN NGFW

Objective: Run the WannaCry kill chain external scenario with an emphasis on assessing the perimeter security controls that are supposed to protect the webservers in the dmz-web subnet.
Requirements:
* Access to Threat Simulator portal.
* Access to the Palo Alto Networks NGFW.

Steps
1. Login to https://threatsimulator.cloud. If you haven’t done so already, open a tab in your browser and login with the credentials that you have been provided by your training host.

   1. In the Topology section, ensure the WebAgent and at least one of the branch-agents (i.e. BranchAgent1) are displayed, have a path to the Dark Cloud, and also should have internal connections to each other as depicted below:

      ![Threat Modeling](/images/lab3_threat_modeling_4.png)

   2. Click on the circle for the line that connects the WebAgent to the Dark Cloud and create a new Security Profile, e.g. “PAN”, which includes an entry for Palo Alto Networks – Firewall Rule and Palo Alto Networks – IPS Signature.

      ![Threat Modeling](/images/lab3_threat_modeling_5.png)

   3. Provide a name, such as “PAN”, then click on Save & Apply. By clicking on the appropriate circles, apply the same PAN Security Profile for the path between WebAgent and BranchAgent1 as well as a Security Profile between BranchAgent1 and the Dark Cloud.

   4. Navigate to the Agents section, which provides additional agent details such as the public IP addresses that are discovered by the Dark Cloud and also the private IPs that are reported by the agents to the Dark Cloud:

      ![Threat Modeling](/images/lab3_threat_modeling_6.png)
 
      Optional: Populate the Location fields for each agent so they can be identified by region in the summary dashboard. For example, assign BranchAgent1 to “Branch office” and WebAgent to “DMZ.”
 
2. Access the assessment’s additional information and ladder diagram:

   1. Navigate to Assessments -> Kill Chain Security -> WannaCry Infection and Spread – External source:

      ![Threat Modeling](/images/lab3_threat_modeling_7.png)

      Click on the link: “Open full-size image” to open the ladder diagram, which will be in a new tab.

      Note: There are two variations for WannaCry Infection and Spread. The assessment with the Internal designation is intended to be utilized in another lab.

   2. Ladder Diagram Representation:

      Ladder diagrams are graphical representations of execution flows and are one of the most efficient methods of representing high-level workflows, especially in stages. In the case of the WannaCry workflow, this translates to the emulated threat actors employing their efforts to compromise a target.
      
      Each stage of the Kill Chain is represented as an audit and the vertical entities represent either the internal agent (target) or a dark cloud entity that is responsible for a specific emulated service that is required for each audit to be simulated in a realistic manner.

      It is important to consider that Threat Simulator hosts all required services to carry out the attacks including services such as DNS for hostname resolutions, ToR nodes for anonymous tunneling, and Command & Control server. This not only provides Threat Simulator additional flexibility but also ensures safety by not interfering with production network elements.

      Figure 2-1: Sample screenshot of the WannaCry Infection and Spread Ladder Diagram:

      ![Threat Modeling](/images/lab3_threat_modeling_8.png)

3. Navigate to Scenarios section to Create a Scenario:

   1. Click on “Create a Scenario.”

   ![Threat Modeling](/images/lab3_threat_modeling_9.png)

4. Assign the agents to the newly created scenario:

   ![Threat Modeling](/images/lab3_threat_modeling_10.png)

   1. Click on “Create and Run Scenario”. Note: You may be required to accept the terms.

   {{<note>}}
   Note: In this scenario, the Dark Cloud will attempt sending the WannaCry related exploits directly to the WebAgent, which resides in the dmz-web subnet and will be the first target. Thereafter, the WebAgent, as an emulated infected agent, will attempt to perform lateral movement towards BranchAgent1.
   {{</note>}}

5. Observe the running scenario: As the scenario runs, the GUI will expand into details to display results of each audit in a tabular view that displays the result of each audit in real-time. The amount of time required to run the scenario will depend on the number of audits that are required to be executed and audits are skipped if an attack is blocked earlier in the Kill Chain:

   ![Threat Modeling](/images/lab3_threat_modeling_11.png)

6. Determine the final score: Once the assessment’s status is in the Completed stage, it is suggested to wait for the Detection Score (SIEM) to be compiled and displayed as a percentage. The process for determining this score involves retrieving the events from the SIEM, which can incur additional time:

   ![Threat Modeling](/images/lab3_threat_modeling_12.png)

7. Analysis of results: After a few minutes, the assessment should have been completed and the results should be in, including the SIEM Detection Score. It should be obvious that the firewall policy for the dmz-web subnet is not configured effectively to protect it from the vulnerabilities that are associated with WannaCry since malicious traffic events from the Dark Cloud were able to successfully execute five stages of the Kill Chain without disruption. However, the policy enforcing traffic from the dmz-web subnet to Branch was indeed effective as it is evident with the Blocked result in Audit 

   1. Click on Audit 6 (Exploitation) – Details to access additional information:

      ![Threat Modeling](/images/lab3_threat_modeling_13.png)

   2. In the new window under the tab “Audit Results”, expand on the audit to access the SIEM alerts:

      ![Threat Modeling](/images/lab3_threat_modeling_14.png)

      The first and last captured SIEM entries should be from Threat Simulator indicating that an audit is about to start or end with specific details as the events are carried out by the appropriate agents. In between, the security control, which is the Palo Alto Networks firewall, is then supposed to fire alerts to the SIEM indicating malicious activity.

      Note: It is also possible to generate the PCAP file outputs by clicking on the   button in the PCAP column. PCAP generation is executed by re-running that specific audit whilst enabling instrumentation with the objective of providing the end-user with the Dark Agent (Dark Cloud) and client-based Agent PCAPs. This level of dual perspective is designed to allow the end user to gain internal and external packet capture insight.

      Optional: To view additional information on the captured SIEM alert, expand on the applicable item (i.e. #6 in the above screenshot). Advanced option: You may also corelate this directly in the Splunk instance.

   3. Click on **CLOSE X (top-right)** to close the dialog.

8. Remediation:

Since this is a kill chain scenario, the key to remediate this vulnerability is to disrupt the kill chain as early as possible. The further along the chain a threat actor advances, the more difficult it is to defeat them whilst exponentially incurring valuable resources such as Security Operations (SecOps) within organizations.

Threat Simulator provides recommendations that are specific to the security controls that are configured in the path, which is accessible by accessing Audit 1. Exploitation … “Details”:

![Threat Modeling](/images/lab3_threat_modeling_15.png)
 
   1. Click on Recommendations tab to obtain the comprehensive list of remediation recommendations that can be applied. For end-users that are interested in creating custom objects and policies in their firewalls, they can retrieve all applicable signature IDs from Threat Simulator that are applicable to the security control such as Palo Alto Networks signature IDs: 55511, 54435, 32422, etc. For the purpose of this lab, a simple Default profile will be utilized as that will cover the relevant signature IDs that are required to disrupt this kill chain.

      {{<note>}}
      Note: Customized and vendor-specific recommendations and remediation guidelines built into Threat Simulator is a key differentiator against our competition, which are known to have much weaker remediation capabilities.
      {{</note>}}

      ![Threat Modeling](/images/lab3_threat_modeling_16.png)

   Click on CLOSE X (top-right section) to close the dialog.

9. Application of remediation on Palo Alto Networks:

   1. Open a tab in your web-browser to login to the Palo Alto Networks VM-Series GUI.

   2. Access Policies -> Security to retrieve all policies currently configured.

   3. Click on Inbound – DMZ – SMB Services link to access the Security Policy Rule dialog:

      ![Threat Modeling](/images/lab3_threat_modeling_17.png)

   4. Ensure that Profiles is the type selected: Actions -> Profile Setting -> Profile Type: “Profiles.”

   5. Set the Vulnerability Protection dropdown to default and click OK:

      ![Threat Modeling](/images/lab3_threat_modeling_18.png) 

   6. Once the changes are made, make sure to Commit (top-right) the changes:

      ![Threat Modeling](/images/lab3_threat_modeling_18b.png) 

   7. Confirm the commit by ensuring “Commit All Changes” is selected then clicking on “Commit:”

      ![Threat Modeling](/images/lab3_threat_modeling_19.png) 

      {{<note>}}
      Note: In the context of Palo Alto Networks VM-Series next-gen firewall, the default vulnerability profile applies the default action to all client and server critical, high, and medium severity vulnerabilities. Since WannaCry vulnerabilities are associated with high severity, the default profile should be sufficient to disrupt the kill chain but for other lower severity vulnerabilities this may not be the case.
      {{</note>}}

10. Re-run assessment:

   1. Proceed back to your browser tab that is displaying the Threat Simulator session.

   2. Navigate to Dashboard -> Scenario Results and re-run the WannaCry-WebToBranch assessment by clicking on the   button under the Actions column.

      ![Threat Modeling](/images/lab3_threat_modeling_20.png)

      If the Palo Alto Networks VM-series firewall was configured correctly, there should be a block result for the first stage (Exploitation) as depicted the below screenshot:

      ![Threat Modeling](/images/lab3_threat_modeling_21.png) 

11. Final post-remediation result:

In addition to achieving a prevention score of 100% it is also beneficial to ensure that the SIEM registered the attack from the appropriate security control. Navigating to the details of the Blocked audit and accessing the SIEM section will reveal that the security control (Palo Alto Networks) did indeed successfully register the attack to SIEM.

   1.  Follow the instructions from Step 8 to view the details for the new blocked Audit results. 

   ![Threat Modeling](/images/lab3_threat_modeling_22.png) 

{{<note>}}
  The Source column is populated with the IPv4 address of the Dark Agent in the cloud and the Destination column is populated with the private IPv4 address of the agent within the organization. The source IPv4 address will almost certainly differ for each test run.
{{</note>}}

### Conclusion:

According to Verizon’s Data Breach Investigations Report 2020 (DBIR), more than 60% of all malware-related incidents were ransomware and 70% of these breaches involved external actors. Moreover, ransomware is having an increasingly greater impact on organizations than ever before since the attacks are no longer focusing on a single target but are focused on moving laterally deeper into the infrastructure of an organization, which can further target business critical systems.

It is therefore critical that the Security Operations (SecOps) groups of these organizations implement network segmentation that can contain the damage and prevent other systems from being compromised as collateral. In addition, the need for continuous assessment to find misconfigurations, gaps, and sabotage has never been stronger. This is where Keysight’s Threat Simulator provides tremendous value.

## Exercise 2:  WannaCry kill chain Lab – Internal lateral movement

**Objective**: Simulate the WannaCry Kill Chain lab with an emphasis on assessing internal security controls that are supposed to protect malicious traffic that is sourced from an internal source within a given environment.

The first WannaCry Kill Chain was focused for an external source, hence testing perimeter security. This exercise is intended to focus on the internal variant of the WannaCry Kill Chain that emulates a scenario of an infected host performing lateral movement and eventually attempting to reach a Command & Control entity, which is in this case, the Dark Cloud.

Requirements:
* Access to Threat Simulator.
* Access to the Palo Alto Networks NGFW.

Steps:
1. Login to Threat Simulator:

   If you have not followed Exercise 1, ensure that at least Step 1 of Exercise 1 is carried out to ensure a Palo Networks IPS Security Profile is configured between BranchAgent1 and WebAgent.

2. Access the assessment’s additional information and details:

   1. Navigate to Assessments -> 11. Kill Chain Security -> 16. WannaCry Infection and Spread Internal.

   2. Click on the magnifying glass icon to access more details:

      ![Threat Modeling](/images/lab3_threat_modeling_23.png)  

      ![Threat Modeling](/images/lab3_threat_modeling_24.png "Figure 2-1: Sample screenshot of the WannaCry Infection and Spread Internal list of audits:") 

      This table of audits is useful for determining the specific MITRE ATT&CK™ techniques that are utilized for this assessment.

      As part of Security Operations (SecOps) best practices, security engineers utilize frameworks such as MITRE ATT&CK as part of their threat modeling and they also incorporate a document known as the Adversary Emulation Plan (AEP), which is typically a tabulated document with ATT&CK technique IDs, descriptions, plan of action, and timeframes for execution. With the above table from Threat Simulator, SecOps engineers can corelate the specific ATT&CK techniques that are in the assessment and compare it with their AEPs.

      Click on **CLOSE X (top-right)** to close the dialog.

3. Execute scenario:

   1. Execute a new scenario, directly from the assessment section by clicking on the button:

      ![Threat Modeling](/images/lab3_threat_modeling_25.png) 

   2. Select the fields as depicted below and click on Add and Run Scenario:

      ![Threat Modeling](/images/lab3_threat_modeling_26.png)  

4. Analyze results:

   After several minutes, the results should reveal that there are no security controls to prevent the attack from lateral movement. Hence, prevention and detection scores are 0%.

   ![Threat Modeling](/images/lab3_threat_modeling_27.png) 

5. Remediate:

   1. Open a new browser tab and login to the Palo Alto Networks VM-Series NGFW.

   2. Access the LATERAL – Branch - DMZ security policy by clicking on the link:

      ![Threat Modeling](/images/lab3_threat_modeling_28.png) 

   3. Update the Vulnerability Protection from None to default and then click on OK:

      ![Threat Modeling](/images/lab3_threat_modeling_29.png) 

      Once the changes are made, make sure to Commit (top-right) them:

      ![Threat Modeling](/images/lab3_threat_modeling_30.png)

6.  Re-run assessment:
   1. Proceed back to Threat Simulator. Click on the Run Scenario button:

      ![Threat Modeling](/images/lab3_threat_modeling_31.png)

      Once the scenario completes, it should yield a prevention and detection score of 100% - therefore, indicating lateral movement from the branch subnet was successfully blocked from the branch subnet towards the dmz-web subnet:

      ![Threat Modeling](/images/lab3_threat_modeling_32.png) 

7. Corelate the events from Threat Simulator in the Palo Alto Networks VM-Series firewall:

   1. Login to Palo Alto Networks VM-Series Firewall (new tab or existing tab with the previous session).

   2. Navigate to Monitor -> Logs -> Threat.

   3. Click on the latest entry to get more details:

      ![Threat Modeling](/images/lab3_threat_modeling_33.png) 

      Figure: Sample screenshot of the threat detected by Palo Alto Networks VM-Series Firewall and the specific threat-ID:

      ![Threat Modeling](/images/lab3_threat_modeling_34.png)  

   Advanced Steps (optional and time permitting):
   * Corelate this back to the details in Threat Simulator’s Audit Results along with the timestamps.
   * Retrieve the PCAP from Threat Simulator and corelate the IPv4 details including the port numbers.

### Conclusion:

Threat Simulator provides a powerful, yet easy-to-use user interface for security engineers to model threats such as WannaCry, which has the ability to perform lateral movements internally within their security infrastructure. Moreover, recognized techniques from MITRE ATT&CK™ are utilized and are associated with each audit:

* **T1018** – Remote system discovery: agents discover each other via TCP port: 445.
* **T1071** – Standard application layer protocol: internal agents performing lateral movement via SMB exploit.
* **T1105** – Remote file copy: internal agents obtaining additional software via ToR emulated services. 
* **T1088** – Bypass user account control: internal agents using elevated privileges to simulate file encryption.

Whilst this exercise deliberately utilizes a misconfigured environment, it is worth noting that the majority (67%) of real-world reported data breaches were as a result of errors such as misconfiguration and mis-delivery. For more information on data breach statistics, refer to Verizon’s 2020 Data Breach Investigations Report.

Security engineers that implement firewall policies are still human (at the time of writing this exercise) and they are capable of mistakes, which can lead to vulnerabilities that eventually lead to breaches. This is where Threat Simulator adds tremendous value to continuously assess such situations in order to protect customer networks by not only detecting the vulnerabilities but also providing valuable step-by-step and vendor-specific remediation instructions.


## {{% heading "whatsnext" %}}
* Lab-4 [Web Application Firewalls](/docs/tutorials/waf-tutorial/).
