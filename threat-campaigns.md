---
title: "Lab8: Threat Campaigns"
linkTitle: "Lab8: Threat Campaigns"
weight: 100
description: >-
     Page description for heading and indexes.
---

## What you will learn

* Introduction to Threat Campaigns
* Maintaining an up-to-date database
* Custom Threat Campaigns
* EDR mitigation for specific audit

## Introduction to Threat Campaigns

Threat Campaigns serve as an invaluable tool in assessing the strength of your endpoint cybersecurity controls. It leverages Indicators of Compromise (IOCs) observed in the threat campaigns documented by various entities in the cybersecurity field, providing the first line of defense against known threats. New threat campaigns are released daily by Threat Simulator, as soon as a new threat is observed. Older threat campaigns are also updated constantly, if new IOCs/IOBs are observed upon further analysis.

## Types of audits

* **Malware Campaign - Network Transfer** is a type of audit that downloads a malicious file in the memory of the assessed endpoint.
* **Malware Campaign - Save on Disk** is a type of audit that downloads a malicious file on the disk of the assessed endpoint.
   {{< note >}}
   Both audits are designed to test endpoint security products such as AVs and EDRs for known malicious file signatures. The audits fail if the downloads are successful and the malware is not detected within 30 seconds, by default.
   {{< /note >}}
* **Malware Campaign - Visit Remote Host** is a type of audit that establishes a network connection to a remote host using an HTTP GET request. This is designed to test IP reputation and packet inspection systems. The audit issues a request with only Host and User-Agent headers set, revealing only the public source IP of the request. No customer data is added or sent via the HTTP GET request, since the purpose is to simply test if a connection is possible, revealing a potential weakness in the network security policy. The audit fails if the request is successfully received and accepted by the remote host.

## Multi-layered approach

* **Online updates** is a solution to make sure that our cloud solution and all the on-premise systems of our clients are up-to-date with assessments made based by the latest founds. This means that each system that is connected to the internet can access our servers in order to download the latest threat campaign updates.
* **Auto configuration** is an option that we offer in order to automatically execute the new assessments brought by the online updates mechanism. The new assessments can be executed right after update or at a scheduled time.
* **Custom Threat Campaigns** is a flexible solution for a cybersecurity intelligence team to intervene in the threat analyze process by creating their own custom Threat Campaigns.

## Custom Threat Campaigns

A straight way to personalize the range of assessments is to upload a custom malware assessment to Threat Simulator as a Threat Campaign zip archive and execute it with auto configuration mechanism or on demand. The resulted custom Threat Campaign is an assessment that contains a set of audits defined using four types of IOCs that can be given by the user:
* File Hashes
* Hostnames
* URLs
* IPv4 addresses

Each audit does one of the following:
* Download over the network a malware file that has the given file hash
* Download and save to disk a malware file that has the given file hash
* Simulate https/https access for the given hostnames, IPv4 addresses and URLs

The user-selected malware files, together with the specified IOCs are archived into a zip archive that can be uploaded to Threat Simulator in order to create run the assessment.

## Exercise 1: Enable Auto Configuration mode

Steps:
1. Make sure the agent is installed on the endpoint
   a. Login to your provided Windows endpoint (**x-S01-BRANCH3**) via Remote Desktop (RDP) client with the provided admin credentials.
      {{< note >}}
      This system already has EDR Sentinel One installed.
      {{< /note >}}
   b. Make sure Threat Simulator Agent is installed and if not, please go back to Lab 7 in order to install it.

2. Navigate to https://threatsimulator.cloud on your local machine
3. Login in with your provided *Threat Simulator Credentials*
4. Navigate to *Assessments -> Threat Campaigns* tab
   On this page you can notice all the Threat Campaign assessments that have been uploaded.
5. Select the *Auto Configuration* tab
   ![Auto Configuration Tab](/images/lab8_auto_config_tab.png)
6. From the right side panel, select the agent on which you want the assessment scenarios to be executed on, select the time *As Soon As Added*, *Accept the terms* and *Activate*
   ![Auto Configuration](/images/lab8_auto_config.png)
   From now on, if new Threat Campaigns are uploaded by the online update mechanism or manually by the user, scenarios will be created and executed automatically.

## Exercise 2: Create a custom Threat Campaign for a potential online threat

1. Look at this original threat report https://www.zscaler.com/blogs/security-research/surge-fake-fifa-world-cup-streaming-sites-targets-virtual-fans.
   a. One indicator of compromise listed is a fake web site with this URL "linkedin[.]com/pulse/official-fifa-world-cup-2022-live-micker-hukkker" through which victims are enticed to visit a malicious site claiming to provide a free service. The site then redirects to a fake streaming site hosted on Blogspot and users are prompted to create an account for free service access. Visitors to many of these fake streaming sites are prompted to provide payment card details within form templates.
   b. Another listed indicator of compromise is the hash of the malicious file "09FAF066833D24B049DBC3C824AE25E3". The reported malware campaign works by injecting malicious JavaScript code into poorly secured content management systems CMS (i.e. Wordpress, Joomla). Threat actors can then lure victims to download the infecting remote access tool file by displaying a notification that the user is missing critical browser updates.
2. Download the workshop malware archive sample
   a. For this lab, you are provided a malware archive sample from our database of assessments: ![Malware Archive](/files/custom_malware_archive.zip). The archive is safe to be downloaded on local machine as it will be armed only after upload into Threat Simulator.
   b. The zip file encryption password: keysight
   c. Download the archive and extract it on your local machine
   d. Notice the content of file ***threat_campaign.spec*** which specifies the IOCs of type hash and URL
   ```shell
      # Custom Threat Campaign
      
      # Name: Custom Threat Campaign Workshop
      # Description: This assessment includes checks for ATI malware and URLs
      # Report: https://cyble.com/blog/vietnamese-threat-actors-multi-layered-strategy-on-digital-marketing-professionals/
      # Industries: Defense, Government, Infrastructure, Telecommunications
      # Regions: Africa, Asia, Central Asia, Europe, North America, Oceania, South America
      
      malicious_file.exe 0a4dced7bb30a6ee836eb7ec61ba9bb21cae9a234e2f663234778bb71f1ec438
      
      https://file-examples.com/wp-content/storage/2017/02/file-sample_100kB.doc
   ```
   {{< note >}}
      i. The attributes Name, Description, Report, Industries, Regions represents the metadata of the assessment and help individualize the assessment
      ii. *malicious_file.exe* represent the file name containing the encrypted malware code
      iii. Next to the file name is the unique sha256 hash that ensures the authenticity and integrity of the file
      iv. On the last line there is the URL that the agent will try to access from the endpoint
   {{< /note >}}
3. Create the assessment in Threat Simulator
   a. Navigate to https://threatsimulator.cloud on your local machine
   b. Login in with your provided *Threat Simulator Credentials*
   c. Navigate to *Assessments* -> *Threat Campaigns* tab
   d. Select the upper right-hand side button *Create Custom Threat Campaign*
      ![Create Custom Threat Campaign](/images/lab8_create_assessment.png)
      The Create Custom Threat Campaign dialog box opens.
   e. Select *Choose File* to select the Threat Campaign zip archive.
   f. Enter the zip file encryption password.
   g. Select *Create Custom Threat Campaign* to upload the file to Threat Simulator.
   h. A new Threat Campaign content panel is added in the Threat Campaigns window
      ![Custom Threat Campaign Tile](/images/lab8_custom_tc_tile.png)
   i. Press on the content panel title and a new modal will appear, displaying the assessment audits and metadata. You can expand each audit to view more details.
   j. As you have configured *Auto Configuration* mode for Exercise 1, the scenario will be executed automatically
   k. While the scenario is executing you can login into the endpoint machine and notice that the malware file is downloaded into the agent's configured execution folder
      ![Agent Execution Folder](/images/lab8_exec_folder.png)
      What is the obfuscated name of the malware file?
4. Observe the results
   a. Navigate to *Dashboard* -> *Scenario Results* and notice the results
      {{< note >}}
      If the malware file could be downloaded and the remote URL accessed with a GET request, then all audits will have status: Failed
      {{< /note >}}

## Exercise 3: Remediation via policy and IoCs

1. Block the malware file hash on Sentinel One EDR
   a. Ask your instructor to create a blocking rule on the EDR with the SHA1 hash displayed under the audit **Malware Campaign - Save on Disk**
      What is the SHA1 hash?
   b. Re-run an individual audit
      i. From *Dashboard* -> *Scenario Results*, expand the executed scenario details and select the *Details* button
      ii. Expand the audit **Malware Campaign - Save on Disk** and select the *Rerun audit* button
         ![Agent Execution Folder](/images/lab8_rerun_audit.png)
2. Observe the new results
   a. The malware file was blocked and quarantined by the EDR, so the audit **Malware Campaign - Save on Disk** should have the status: **Passed**
