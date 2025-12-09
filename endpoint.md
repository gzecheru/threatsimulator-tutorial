---
title: "Lab7: Endpoint controls"
linkTitle: "Lab7: Endpoint controls"
weight: 100
description: >-
     Page description for heading and indexes.
---

## What you will learn

* Introduction to EDR.
* Difference between EDR and XDR.
* Learn how to deploy the Windows Native agent.
* Integrate Threat Simulator with a third-party Endpoint control.
* Run ATT&CK TTPs including kill-chains.

## Introduction to Endpoint Detection and Response (EDR)

Endpoint Detection and Response (EDR) technologies provide a range of telemetry to enable security professionals to discover malware that is difficult to find. These solutions come with advanced policy options and such options allows security teams to utilize them to allow their endpoints to remain resilient against the changing threat landscape. Well implemented and managed EDR solutions enable advanced threat discovery across all endpoints, providing visibility of all end-user activity (malicious or with intent), incidents, and intrusions.

## What is an XDR?

XDR is the evolution of EDR, Endpoint Detection, and Response. While EDR collects and correlates activities across multiple endpoints, XDR broadens the scope of detection beyond endpoints to provide detection, analytics, and response across endpoints, networks, servers, cloud workloads, SIEM, and much more.

This provides a unified, single point-of-view across multiple tools and attack vectors. This improved visibility provides contextualization of these threats to assist with triage, investigation, and rapid remediation efforts.

XDR automatically collects and correlates data across multiple security vectors, facilitating faster threat detection so that security analysts can respond quickly before the scope of the threat broadens.  Out-of-the-box integrations and pre-tuned detection mechanisms across multiple different products and platforms help improve productivity, threat detection, and forensics.

## Keysight's support for Threat Simulator

Threat Simulator has three major categories for assessing the efficacy of EDR controls:
* Endpoint assessments for Microsoft Windows:
   * Implementation of MITRE ATT&CK Tactics, Techniques, and Procedures.
* Endpoint Kill-chain
   * Implementation of MITRE ATT&CK Software Threats
* Priority Risk Mitigation: 
   * Validation of Security controls (Network, Endpoint, and Email) against the latest malware-based threats that include Ransomware, Adware, Trojans, and PUAs.


## Exercise 1: Install the Windows Agent

The sandbox setup that you have is pre-installed with two Microsoft Windows 10 instances and the first one (**BRANCH-3**) is preconfigured with the default policies of Sentinel One installed and the second instance (**BRANCH-4**) does not have an EDR installed and is therefore configured with the bare-minimum security. The purpose of this exercise is to install a Threat Simulator Windows-native agent on both endpoints for running assessments to validate host-based security controls such as the Sentinel One EDR that is already installed.

Steps:
1. Login to first Windows Endpoint (BRANCH-3) via your Remote Desktop (RDP) client to EIP-2 on port 301 with your provided admin credentials
   1. Important note for Windows users: you may have to prefix the username with a backslash to avoid defaulting to the **KEYSIGHT** domain.
   ```shell
   \admin
   ```
   ![Remote Desktop Example](/images/win10-rdp-sample-connect.png)
   
2. Once logged in, open Chrome (preferable) or Microsoft Edge
3. Navigate to https://threatsimulator.cloud if the browser is not there already
4. Login in with your provided *Threat Simulator Credentials*
5. Navigate to *Agents* -> *Deployment* tab -> *Windows Native* tile
6. Before installing the Threat Simulator agent, install Sysmon  from Windows to facilitate with the IoC detections on the endpoint:
   1. Navigate to the URL outlined in the link in a new tab, download Sysmon, and extract the files.
   2. Launch command prompt as Administrator and make sure you select *Run as administrator* is selected.
   
   ![Endpoint Lab](/images/endpoint_6_2.png)
   
   3. Navigate to the Sysmon directory via the command prompt and run:
   ```shell
   Sysmon64.exe -i
   ```
   ![Sysmon](/images/endpoint_sysmon_command.png)
   
   4. Follow the prompts (select Agree)
   5. Close the command prompt or minimize
   6. Navigate back to the Threat Simulator browser tab from step **3**
7. Threat Simulator agent can now be installed
   1. Download the Agent Installer in the Deployment section of Windows Native tile from step **5**
   2. Navigate to the location of the Downloads directory or where ever the file is stored
   
   ![Endpoint agent installer](/images/endpoint_agent_installer.png)
   
   3. Double click on the file and click on **Run** (to dismiss the security warning) and then **Next**, **Next**, and **Install** to start the agent installation. This may take a few minutes.
   
   ![Install dialog](/images/lab7_init_dialog.png)
   
   4. In the password textbox, enter your provided password for the admin user, which you used to login to the session, and click on *Next*
   
    ![Install dialog password prompt](/images/lab7_password_dialog.png)
   
8. The Agent installer will now run a series of checks to ensure environmental settings are optimal and if they are not clicking on the "i" icon will provide more information.
9. Once all is green, click on *Install* to proceed

![Endpoint Success Precheck](/images/endpoint_successful_precheck.png)

10. Click Yes on the dialog that requests for various registration modifications
11. Make sure the status of all services all green (Agent, Core, and Runner)

![Endpoint All Checks Passed](/images/endpoint_all_checks_passed.png)

12. The agent should now appear in the Threat Simulator *Agents* section as *Online*
13. Minimize the browser instance and the agent dialog
{{< note >}}
It's highly recommended to exclude both the Temp Directory and Execution Directory in the EDR/EPP's policies as they are used for temporary staging of files, which can include malware. Creating the exception will prevent Threat Simulator's execution flow (to run assessments) from being interrupted. For this lab, your instructor has already set this.
{{< /note >}}

## Exercise 2: Enable the Sentinel One <-> Threat Simulator integration

1. Back to Threat Simulator: navigate to *Settings* -> *EDR*
2. Click on *+ Add Integration*
3. Select *Sentinel One Threats* and enter the following for the API Base URL:
```shell
     https://usea1-015.sentinelone.net/web/api/v2.1
```
4. For the Authorization Client Secret, enter the token provided, for e.g.:
```shell
     KKabjM5NrttLNP1L1GnYTSgeQKl7DXfVC8dVU9SSmvIx8Chfkh1MXm98f0U4Ga79QbBJpiqdMEjydq6I
```

![Endpoint EDR Token](/images/endpoint_url_token.png)

5. Click on Save and Enable
6. There should now be a tile that represents **Sentinel One Threats** with an *Test* button.

![Endpoint EDR Integration](/images/endpoint_edr_integration_tile.png)

7. Click on the Test button and console output should look like:
```shell
Testing: SentinelOne Threats
Configuration Test: Complete
Feb 07, 2022, 1:03:29 PM Queries Events request - STARTED
Feb 07, 2022, 1:03:29 PM Queries Events request - OK
```

8. To ensure Threat Simulator knows that *BRANCH-3* has this integration, the association should be made in the topology view.
9. Navigate to **Agents** -> **Topology** and locate the link/connection between the agent the Dark Cloud and click on the circle to configure the path security profile.

![Endpoint Security Profile circle](/images/endpoint_security_profile_circle.png)

10. Create a new Security Profile (delete any residual profiles that may have already been created) and add **Palo Alto Networks** and **Sentinel One** as the controls in this path:

![Endpoint Security Profile dialog](/images/endpoint_security_profile_dialog.png)

11. Provide the new security profile with a name (i.e. *Profile-PAN-S1*), click **Save & Apply**, and finally click on **Close** to dismiss the dialog.
12. Threat Simulator now can provide the supported remediation suggestions and/or SIGMA rules for results that pertain to this agent, specific path, and vendor options.

## Exercise 3: Create a customized ATT&CK assessment (Credential Dumping)

{{< note >}}
Your instance EDR may be in Detection only mode (as opposed to Prevention mode) and as a result you may only see Detection Scores incrementing. To validate the efficacy of Endpoint controls, it is standard practice to configure host-based endpoint controls such as an EDR to be in Detection only mode.
{{< /note >}}

1. Navigate to *Assessments* and select the *MITRE ATT&CK* tab, which should present our implementation of ATT&CK Navigator
2. Scroll over to the *Credential Access* tactic

![Endpoint Attack Navigator](/images/endpoint_attck_navigator.png)

3. Scroll down and select OS Credential Dumping so it's highlighted blue and click on **Audits Selected** link in the bottom-left section of the tile.

![Endpoint Technique 14 audits](/images/endpoint_os-cred-dumping-tile.png)

{{< note >}}
By default, all audits for a given asssessment are selected and so for this technique all 14 will be selected by default.
{{< /note >}}

![Endpoint Technique](/images/endpoint_os-cred-radio-button.png)

4. Deselect all by clicking on the checkbox at the top: *[] Enabled* and the radio button for all audits should be disabled.

![Endpoint Credential Dumping Enable Button](/images/cred-dumping-enable-button.png)

5. Enable the following by selecting the respective radio buttons:
   * OS Credential Dumping - gsecdump: Dump LSA secrets from the Registry
   * OS Credential Dumping - Invoke-Mimikatz: Dump LSA secrets from memory (Local PowerShell script)
   * OS Credential Dumping - LaZagne: Dump LSA secrets from the Registry

   ![Endpoint Select SubTechniques](/images/cred-dumping-select.png)

6. OS Credential Dumping tile should now indicate *3/15 Audits Selected*

![Endpoint Technique 3 audits](/images/endpoint_technique_screenshot_3_audits.png)

7. In the above menu-bar, select *Create Assessment from Selections*

![Endpoint Create Assessments from Selections](/images/endpoint_create_assessment_from_selections.png)

8. Provide a name and description and click on *Save and Run Scenario*

![Endpoint Create Assessments 3 Audits](/images/endpoint_create_assessment_3_audits.png)

9. In the *Create a Scenario* page, select the Endpoint and provide a name (i.e. Credential Dumping test)
10. Click on *Create and Run Scenario*
{{< note >}}
You can click on *Details* to analyze the results at the audit level while the assessment is running
{{< /note >}}
11. After about two minutes the results should be available
{{< note >}}
The Detection Score can take longer as it has to retrieve and correlate the results from the EDR
{{< /note >}}
13. Go back (or log back in) to the Windows Endpoint and in the tray click on the Sentinel One icon to bring up the dialog

![Endpoint EDR Windows Tray Icon](/images/endpoint_edr_windows_tray_icon.png) 

14. What do you see? Are there any mismatches with Threat Simulator and Sentinel One's alerts?
15. Compare  with  Threat Simulator results:

Sample Threat Simulator results (_results may vary_):
| #  | Audit Name | Prevention | Detection |  Result |
| :-:| :---------:|:-----------------:|:--------------------------:| :---------------------:|
| 1 | ..gsecdump: Dump LSA secrets from the Registry               | Allowed | Alert | Failed |
| 2 | ..Invoke-Mimikatz: Dump cached domain credentials (Local..)  | Blocked | Alert | Passed |
| 3 | ..LaZagne: Dump cached domain credentials from the Registry  | Allowed | None | Failed |

## Exercise 4: Run a kill-chain

1. Navigate to *Assessments* -> *Assessments View*
2. In the Search bar, search for *DarkSide* and this should return multiple results. For this lab, select **Endpoint - DarkSide Post-Exploitation**.

![Endpoint Darkside Assessment](/images/endpoint_darkside_assessment.png)

3. Select and run *Endpoint - DarkSide Post-Exploitation*
4. In the *Create a Scenario* dialog, select your endpoint, name your scenario (i.e. DarkSide Kill-chain), accept the terms.
5. Click on *Create and Run Scenario*
{{< note >}}
Running a kill-chain should present much more granular results in the logical flow of the kill-chain:
Delivery -> Installation -> Exploitation -> Objective
{{< /note >}}
6. What result do you notice?

Sample Threat Simulator results:
| #  | Stage | Path | Audits | Result | Detection |
| :-:| :---------:|:-----------------:|:--------------------------:| :---------------------:| :---------------------:|
| 1 | Delivery     | STUDENT0X-W1 -> DarkCloud | 1 | Allowed |
| 2 | Installation | STUDENT0X-W1 -> DarkCloud | 1 | Allowed |
| 3 | Exploitation | STUDENT0X-W1 -> DarkCloud | 1 | Blocked |
| 4 | Objective    | STUDENT0X-W1 -> DarkCloud | 1 | Skipped |

The kill-chain was blocked at the start before it could cause any further damage. What if it got through? This leads to the next exercise.

## Exercise 5: Run a kill-chain designed to continue when blocked

1. Recreate the scenario and follow the same steps as in Exercise 4 but will the following modifications:
2. In the *Create a Scenario*, click on *Advanced* to bring up Advanced Settings.
3. Enable *Continue on Block* and click on *Save*.

![Endpoint CoB](/images/endpoint_CoB.png)

4. Provide your scenario with a new name (i.e. DarkSide Kill-chain all stages)
5. Accept the terms
6. Click on *Create and Run Scenario*
7. Make a note of the results

Sample Threat Simulator results:
| #  | Stage | Path | Audits | Result | Detection |
| :-:| :---------:|:-----------------:|:--------------------------:| :---------------------:| :---------------------:|
| 1 | Delivery     | STUDENT0X-W1 -> DarkCloud | 1 | Allowed |
| 2 | Installation | STUDENT0X-W1 -> DarkCloud | 1 | Allowed |
| 3 | Exploitation | STUDENT0X-W1 -> DarkCloud | 1 | Blocked |
| 4 | Objective    | STUDENT0X-W1 -> DarkCloud | 1 | Blocked |

## Exercise 6: Remediation via policy and IoCs

Request your instructor to set the EDR to a much stricter policy and provide the IoCs associated with DarkSide:
1. Click on the Details of the first stage (from Exercise 5) that was allowed.
2. Expand the audit and navigate to the **IOC Summary** tab.
3. Click on the **IOC Summary** link to download the IoCs in a JSON format and provide this to your instructor.
4. Your instructor will then parse this file for IoCs and use relevant objects such as hashes, domains, and URLs to set blocks in either the EDR or the firewall to block traffic.
5. After the changes have been applied, re-run your scenario.

## Exercise 7: Generate an executive report and a scenario report

1. Generate an Executive report: **Reports** -> **Executive Report** tab ->  **+ Generate A New Executive Report**
2. Generate a scenario report for the 2nd DarkSide scneario results:  **Reports** -> **Scenario Report** tab ->  **+ Generate A New Scenario Report** -> locate the DarkSide scenario that you created in the earlier exercise.

## More information about IoCs (Indicators of Compormise)
1. [CrowdStrike](https://www.crowdstrike.com/cybersecurity-101/indicators-of-compromise/)
2. [TrendMicro](https://www.trendmicro.com/vinfo/us/security/definition/indicators-of-compromise)
